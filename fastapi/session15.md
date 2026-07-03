[00:00:00]  
This video tutorial focuses on **making file storage production-ready by migrating uploaded images from local disk storage to AWS S3** in a FastAPI blog application. The application already includes user authentication, password reset, a Postgres database with migrations, and file uploading capabilities. Initially, uploaded profile pictures are processed using Pillow and stored locally, which is acceptable for development but not ideal for production.

[00:00:28]  
The video outlines the **limitations of local file storage** in production environments, especially in **container-based deployments** where file systems are ephemeral, meaning uploaded files may be lost during deployments or restarts. Another issue is scalability: local files are tied to a single machine, making horizontal scaling and switching servers problematic. The recommended and **industry-standard solution** is to use **object storage** services like AWS S3, which are durable, scalable, independent from the application, and widely supported. Learning AWS S3 concepts applies to other S3-compatible object storage providers as well.

[00:02:01]  
Before modifying code, the existing image handling approach is reviewed: images are saved under a local `media/profile_pics` directory, and the current endpoint validates the image size, processes the image with Pillow, and saves it locally. The **process profile image function** currently combines image processing and local file saving. The tutorial aims to **decouple processing from storage**, so the image processing function will output image bytes, and a new function will handle uploading those bytes to S3. Crucially, **image processing itself using Pillow remains unchanged**. Only the storage mechanism transitions from file system to S3.

[00:03:58]  
To interact with AWS services, the video installs **boto3**, the official AWS SDK for Python, explaining how it’s the standard library to learn as many applications rely on AWS. This is installed via the `uv` package manager in the tutorial environment.

[00:05:05]  
Setting up AWS S3 begins with creating an AWS account and accessing the S3 console. The user is instructed to create a **new S3 bucket**, with key points highlighted about bucket naming: 
- Globally unique, lowercase, no underscores  
- Naming example: `fast-api-blog-uploads`  
- Bucket namespace options: global uniqueness vs. account/region-specific uniqueness (the tutorial uses global namespace)  
- Region selection defaults to US East 1, but can be changed as needed

[00:06:44]  
Bucket configuration includes:
- Object ownership set to “bucket owner enforced” with ACLs disabled (modern best practice)  
- Keeping default settings except for **block public access**, which must be partially disabled to allow public read access to specific content (profile pictures) for browsers to load images  
- Carefully unchecking some public block settings while retaining others ensures security while enabling access to the `profile_pics/` prefix  
- This is paired with a **bucket policy restricting public read access to only the prefix** instead of exposing the entire bucket

[00:09:04]  
To enable public reading of profile pictures, the **bucket policy** is created and edited in JSON format. Key details of the policy:
- Version is fixed at `"2012-10-17"` (version date of AWS policy language, not policy age)  
- Effect is `Allow`  
- Action is `s3:GetObject`  
- Resource is scoped to the bucket name plus the `profile_pics/*` prefix  
- This minimizes exposure by granting public read only to profile images, preventing accidental exposure of other files  
- Bucket name in policy must exactly match the bucket name created in S3  
- The video notes propagation delays and common errors at this point

[00:12:06]  
Next, the application requires **permissions to upload and delete images** from S3, implemented via an **IAM policy and IAM user**. 

- IAM (Identity and Access Management) is introduced  
- A new IAM policy is created with JSON content allowing only:
  - `s3:PutObject` (upload files)  
  - `s3:DeleteObject` (delete files)  
- Scoped to the specific bucket and prefix (`profile_pics/*`) for minimal required permissions (principle of least privilege)  
- No `GetObject` permission is included because the app generates public URLs and does not download files internally  
- IAM policy naming is flexible (example: `fast-api-blog-s3-policy`)

[00:14:00]  
An **IAM user** is created to utilize this policy with access keys:
- User name example: `fast-api-blog-s3`  
- Permissions attach the created IAM policy directly  
- Access keys are generated (access key ID and secret access key)  
- Only shown once to the user and must be stored securely  
- The tutorial stores these credentials in the application’s `.env` file (environment variables), emphasizing **never to commit `.env` to version control to avoid security leaks**

[00:19:02]  
The application’s configuration file (`config.py`) is updated to read the new S3-related settings from environment variables:

| Configuration Variable      | Description                                             | Default/Optional                    |
|----------------------------|---------------------------------------------------------|-----------------------------------|
| `S3_BUCKET_NAME`            | Name of the S3 bucket                                    | None                              |
| `S3_REGION`                 | AWS region (e.g., `us-east-1`)                           | Defaults to `us-east-1`           |
| `S3_ACCESS_KEY_ID`          | AWS access key ID for S3 user                            | Optional (for AWS roles usage)    |
| `S3_SECRET_ACCESS_KEY`      | AWS secret access key for S3 user                        | Optional (for AWS roles usage)    |
| `S3_ENDPOINT_URL`           | Optional URL for S3-compatible local endpoints (for testing) | Defaults to None                  |

- Making credentials optional permits usage both locally (with keys) and on AWS infrastructure (using IAM roles picked up automatically by boto3)

[00:20:51]  
In `image_utils.py`, the tutorial refactors the image processing and storage code:
- Removed local filesystem dependencies like `pathlib` and media folder constants  
- Added imports for `boto3`, `run_in_threadpool` (to offload blocking boto3 calls in async environment), and application settings  
- Introduced a helper private function to create or retrieve the S3 client, handling credentials if present or defaulting to role-based credentials  
- Modified the **`process_profile_image`** function to only process the image with Pillow and return:  
  - Processed image **bytes** (using an in-memory `BytesIO` buffer instead of saving to disk)  
  - Generated file name string  
- Removed local file delete functionality  
- Added **new functions to upload and delete images on S3**, which:
  - Use the S3 client  
  - Upload bytes with proper `ContentType='image/jpeg'` to ensure browser-friendly image display (preventing unwanted downloads)  
  - Issue S3 API calls for deleting objects by key  

[00:27:20]  
Because boto3 operations are blocking, the tutorial shows how to wrap these uploads/deletes in **async wrappers using FastAPI’s `run_in_threadpool`** so the async event loop remains unblocked. The **upload** and **delete** functions for profile images are now async and can be awaited in endpoints.

[00:29:18]  
The **`User` model’s** `image_path` property is updated to reflect this new storage design:
- Instead of returning a local file path, it returns a **full public S3 URL** constructed as  
  $$\text{https://}{bucket\_name}.s3.{region}.amazonaws.com/profile_pics/{file\_name}$$  
- The default user image, which remains part of the app package, still uses a local path  
- This hybrid approach allows serving the default image locally while user-uploaded images load from S3

[00:31:14]  
API route handlers are modified accordingly:
- Imports are updated to include new S3 upload functions and boto3 error handling (`ClientError`)  
- The **delete user endpoint** now awaits the async deletion of the profile image from S3 after user deletion  
- The **upload profile picture endpoint** now:
  - Unpacks the tuple from `process_profile_image` (image bytes and file name)  
  - Uploads the processed image bytes to S3 asynchronously  
  - Handles errors by catching boto3 `ClientError` and returning appropriate HTTP 500 errors  
  - Deletes old images only after successful database updates (preserving previous images on failure, avoiding data loss)  
- The **delete profile picture endpoint** is updated similarly to await async deletion logic

[00:36:14]  
Since local media is no longer used, the FastAPI app’s `main.py` is updated to **remove the static mount for the media directory**, keeping only the static directory.

[00:36:50]  
To verify setup correctness, a **separate test script** `check_s3.py` is provided which:
- Uploads a small test file (`test.txt` with “test” contents) to the bucket  
- Deletes the test file  
- Logs success or failure  
- Helps users ensure their bucket, IAM policy, and credentials are correctly configured  
- Common issues identified include:
  - Upload failures mostly result from incorrect IAM policy, bucket name, or credentials  
  - Delete failures often come from missing `DeleteObject` permission  
  - Seeing 403 errors in browser for images usually means bucket policy or public access block settings are incorrect

[00:39:56]  
After confirming the S3 setup works, the developer restarts the FastAPI app and confirms profile picture uploads now go to S3:
- Existing local images are broken (expected) until replaced  
- User uploads a profile picture and the URL points to the S3 hosted image  
- Through the AWS console, the corresponding image is visible inside the `profile_pics/` prefix in the S3 bucket  
- Uploading a new profile image deletes the old image from S3 as expected, maintaining only one file per user

[00:43:03]  
The video also demonstrates how the **delete user endpoint removes the user’s profile image from S3**, switching the user back to the default local profile image.

[00:44:26]  
Regarding migration of existing local images to S3, the video suggests this is out of scope but mentions updating the `populate_db` script to upload images to S3 during database seeding, allowing users to regenerate test data fully on S3.

[00:45:43]  
### Summary of Changes  
- Created an **S3 bucket** with necessary permissions and public read access only for profile image prefix  
- Installed and configured **boto3** for AWS interactions  
- Added S3-related settings to application configuration (`config.py`) with environment variables  
- Refactored image processing to separate **concerns of processing (Pillow) and storage (S3)**  
- Created **async upload/delete functions** running in thread pools to avoid blocking event loop  
- Updated **user model** to return full S3 URLs for images  
- Adjusted FastAPI **routes** for upload and deletion to support S3 handling and error management  
- Removed local media directory mount, transitioning fully to S3-hosted images  
- Provided a **testing script** to validate S3 connectivity  
- Updated database seeding scripts to support S3 image uploads

### Key Insights  
- **Decoupling processing from storage** improves code modularity and adapts the app to production-ready storage solutions.  
- Using **AWS S3 with proper IAM and bucket policies** secures file access, enabling public URLs only on specific prefixes.  
- Employing **async wrappers around blocking calls** like boto3 keeps a FastAPI app responsive.  
- Managing credentials with environment variables and optionally using IAM roles enhances security and deployment flexibility.  
- Careful ordering (upload → database update → old file deletion) prevents data loss on failures.

### Core Concepts  
- **Object Storage (AWS S3)** vs. local file system for scalable, durable media storage  
- **IAM policies and bucket policies** for fine-grained access control  
- **boto3** for Python AWS SDK operations  
- **Async programming patterns in FastAPI** for compatibility with blocking library calls  
- **Security best practices** for handling AWS credentials and public access

This tutorial equips viewers with a practical method to migrate from local image storage to cloud-based object storage, a critical step in scaling and production hardening modern web applications. The approach and patterns used are transferable to many projects involving file uploads and AWS S3 integration.
