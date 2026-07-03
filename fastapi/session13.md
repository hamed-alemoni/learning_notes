[00:00:00]  
This video focuses on **implementing a complete password reset flow** in a FastAPI application. The existing application is a fully functional blog with user authentication, post management, profile picture uploads, and pagination. However, it lacks password management features like resetting or changing passwords. The tutorial aims to build these missing components, covering password reset requests, email sending, and logged-in user password changes.  

Key planned features include:  
- Asynchronous email sending using FastAPI’s background tasks to avoid blocking the event loop.  
- Creation of **secure, unguessable, single-use password reset tokens** with expiration (best practice: expire within 1 hour).  
- Handling security concerns such as avoiding revealing whether an email exists in the system.  

[00:01:28]  
**Security best practices** for password reset tokens emphasized are:  
- Tokens must be **unguessable and unpredictable**.  
- Tokens must **expire quickly**, ideally within 1 hour or less.  
- Tokens must be **single-use**—once consumed, they are invalidated.  
- The system must avoid disclosing if an email is registered (prevents enumeration attacks).  

The tutorial will demonstrate installing dependencies and configuring email settings next.  

[00:01:59]  
The main dependency installed is **`aiosmtplib`**, an asynchronous SMTP library preferred over Python’s built-in synchronous SMTP module. This choice aligns with the async FastAPI architecture to prevent blocking operations. Additionally, **email-validator** is used (included via FastAPI’s standard extras) for validating email strings in Pydantic schemas.  

[00:03:44]  
Email configuration variables are added to the project’s Pydantic settings class (`config.py`), including:  
- **`reset_token_expire_minutes`**: integer for token expiration duration, default 60 (1 hour).  
- SMTP connection settings:  
  - `mail_server`: SMTP host string.  
  - `mail_port`: SMTP port number (587 used for SMTP with STARTTLS).  
  - `mail_username` and `mail_password`: credentials, with password stored as `SecretStr` for security (prevents accidental logging).  
  - `mail_from`: email sender address.  
  - `mail_use_tls`: boolean for enabling STARTTLS protocol.  
- **`front_end_base_url`**: base URL for password reset links in emails, hardcoded for security to prevent manipulation from incoming requests.  

[00:05:27]  
For development email testing, the tutorial uses **Mailtrap**, a cloud-based email sandbox service that captures emails sent during testing instead of actual delivery. Advantages:  
- Cross-platform, cloud-based (no local SMTP server needed).  
- Free tier allows 100 test emails per month.  
- Provides credentials and an easy dashboard for email inspection.  

Steps to configure Mailtrap include:  
1. Create account and sandbox in Mailtrap dashboard.  
2. Copy SMTP credentials (host, port, username, password).  
3. Store these securely in a `.env` file not checked into version control.  

[00:08:42]  
Next, a new module `email_utils.py` is created with important imports and initial setup:  
- Imports Python standard library’s **`email.message.EmailMessage`** to construct email messages.  
- Uses `aiosmtplib` to send emails asynchronously.  
- Uses **Jinja2 templates** for rendering HTML email bodies, similar to the web app’s templates but with email-specific subdirectory for separation (`templates/email`).  
- Imports project settings for email configuration.  

[00:09:48]  
A **generic email sending function** is created with parameters: `to_email`, `subject`, `plain_text`, and optional `html_content`.  
- The email message is composed with appropriate headers.  
- Plain text content is always included as a fallback for email clients with limited HTML support.  
- If HTML is provided, it is added as an alternative content type.  
- The email is sent using `aiosmtplib.send` configured with the server settings.  
- The `mail_password` is retrieved securely via `get_secret_value()` because it is stored as a `SecretStr`.  

[00:11:43]  
A **specialized helper function for sending password reset emails** is defined with:  
- Construction of a reset URL using the front-end base URL and the generated reset token.  
- Rendering of an **HTML email template** with Jinja2 using `templates.env.get_template()` and calling `.render()` with dynamic data such as username and reset URL.  
- Plain text fallback message is also included, which closely mirrors the content of the HTML email.  
- The function sends the email by invoking the common send email function with both plain text and HTML.  

[00:15:15]  
The **HTML email template for password resets** uses:  
- **Inline CSS** for maximum compatibility (style tags often stripped by email clients).  
- **Table-based layout**, a reliable way to keep consistent rendering across email clients.  
- Exclusion of JavaScript as most clients disable it.  
- Content includes blog header, greeting by username, button linking to reset URL, expiration warning (1 hour), and a fallback link if the button doesn’t render properly.  

[00:17:15]  
A **database model** is created to store password reset tokens instead of using JWTs, justified as follows:  
- Tokens are **random, single-use, and stored securely as hashes** in the database.  
- JWTs cannot be invalidated prior to expiration unless a blacklist is maintained, adding complexity.  
- Storing hashed tokens allows invalidation by deleting tokens from the database and ensures tokens cannot be stolen and reused if an attacker accesses the DB.  
- If a user requests a new token, existing tokens for that user are deleted to maintain strict single-use.  

Model fields:  
| Field Name     | Type          | Description                                                       |  
|----------------|---------------|-------------------------------------------------------------------|  
| `id`           | Primary Key   | Unique identifier for the token.                                  |  
| `user_id`      | Foreign Key   | References user who requested the reset.                         |  
| `token_hash`   | String(64)    | SHA256 hash of the token (not the token itself).                 |  
| `expires_at`   | DateTime      | Expiration timestamp of the token.                               |  
| `created_at`   | DateTime      | Timestamp token was created.                                     |  
| `user`         | Relationship  | SQLAlchemy relationship back to user.                           |  

Also, the **user model is updated** to include a relationship to reset tokens with Cascade delete behavior.  

[00:20:21]  
Since a new model was added, the tutorial recreates the database by deleting the SQLite `.db` file for simplicity. Production would require **migration tools such as Alembic** (to be introduced later).  

[00:20:58]  
In `auth.py`, two new utility functions are added:  

| Function               | Description                                                                                               |  
|------------------------|-----------------------------------------------------------------------------------------------------------|  
| `generate_reset_token`  | Returns a **secure random token string** using `secrets.token_urlsafe(32)` (32 bytes for URL-safe base64). |  
| `hash_reset_token`      | Returns the **SHA256 hash** of a given token string via `hashlib.sha256(token.encode()).hexdigest()`.      |  

Explanation:  
- SHA256 is used for hashing tokens instead of a slow password hashing algorithm (like Argon2) because reset tokens are already random and non-predictable. The fast hash suffices to protect stored tokens from compromise.  

[00:24:19]  
New **Pydantic schemas** are added for API validation:  

| Schema Name                | Use Case                                                                                  | Fields                          |  
|----------------------------|-------------------------------------------------------------------------------------------|--------------------------------|  
| `ForgotPasswordRequest`    | For requesting a password reset via email input.                                         | `email` (string)               |  
| `ResetPasswordRequest`     | For submitting a new password via reset token (after following email link).               | `token` (string), `new_password` (string) |  
| `ChangePasswordRequest`    | For logged-in users changing their password (requires current and new passwords).         | `current_password`, `new_password` |  

[00:25:33]  
FastAPI’s **BackgroundTask** feature is explained as a means to send emails without blocking the API response.  
- The server responds immediately; email sending runs in the background after response delivery.  
- If the server crashes during the task, the task is lost; this is acceptable for password reset emails because users can retry requests.  
- For more critical or high-volume tasks, a separate queue system (e.g., Celery) is recommended.  

[00:26:04]  
Three main API endpoints are added to the users router:  

1. **Forgot Password Endpoint** (`POST /forgot_password`)  
2. **Reset Password Endpoint** (`POST /reset_password`)  
3. **Change Password Endpoint** (`PATCH /me/password`) for logged-in users  

The tutorial walks through the imports and preparations.  

[00:28:38]  
### Forgot Password Endpoint Summary  
- Takes `ForgotPasswordRequest` schema input (email).  
- Responds with HTTP status **202 Accepted** and a generic message regardless of the email existence in the system.  
- Queries the user by email (case insensitive).  
- Deletes any existing reset tokens for the user (to maintain single-use guarantee).  
- Generates a new reset token, hashes it, sets expiration time by adding configured minutes to current time.  
- Creates and stores a new password reset token in the database.  
- Schedules the password reset **email to be sent asynchronously** using `BackgroundTask.add_task()` with the *unhashed token* (required by user for the link).  
- Returns a generic success message to prevent email enumeration.  

[00:32:12]  
### Reset Password Endpoint Summary  
- Accepts `ResetPasswordRequest` schema with token and new password.  
- Hashes the submitted token and looks up matching reset token in the database.  
- If no token found or expired: returns generic error `"Invalid or expired reset token"`.  
- Handles SQLite datetime quirks by assigning UTC tzinfo on `expires_at` before expiration comparison.  
- If valid token and user found: updates the user’s password hash with the new password (hashed).  
- Deletes **all** reset tokens associated with the user to invalidate outstanding tokens.  
- Outputs success message on completion.  
- Does **not automatically log the user in** after reset (best practice to require re-login).  

[00:36:30]  
### Change Password Endpoint Summary (logged-in users)  
- Endpoint: `PATCH /me/password`.  
- Requires authentication and current password verification.  
- If current password incorrect, returns HTTP 400 error.  
- On success, updates password hash with new password.  
- Deletes all outstanding reset tokens (in case user had a valid reset token).  
- Commits to database and returns success confirmation message.  
- This endpoint is scoped to the current user (`/me`), simplifying authorization.  

[00:38:52]  
Testing and setup:  
- The tutorial runs a **database population script** with sample users and posts, featuring simple test passwords (`testpassword1!`, etc.).  
- The FastAPI server is started, and API docs are accessed to test endpoints directly.  

[00:39:40]  
Testing the password reset flow via API:  
- Sending a forgot password request with user email returns 202 accepted.  
- Mailtrap confirms receipt of the reset email with both a button and fallback link containing the token.  
- The reset link leads to a front-end page not yet implemented (discussed next).  
- The reset token from the email is copied and used in the API docs to call the reset password endpoint directly with a new password.  
- A 200 OK confirms successful password reset.  
- Login is tested with the new password and verified successful.  

[00:41:59]  
The video emphasizes that the API works independently of front-end UI, allowing any client (e.g., mobile app, command line) to conduct the flow. Front-end templates will be built as a convenience layer later.  

[00:44:08]  
**Front-end routes for password reset UI are added:**  
- `GET /forgot_password` returns a template for users to request the reset link.  
- `GET /reset_password` returns a template page where users enter a new password after clicking the reset email link.  

Important security feature:  
- The **reset password page sets the HTTP `Referrer-Policy` to `no-referrer`** to prevent the token in URL query parameter from leaking to external sites via HTTP Referrer headers.  

[00:45:58]  
Forgot password HTML page:  
- Simple form asks for the user’s email.  
- JavaScript posts form data to the forgot password API endpoint.  
- Upon response 202, a generic success message is shown regardless of email validity.  
- Error messages displayed if applicable.  

[00:47:26]  
Reset password HTML page:  
- Form with two password fields for input and confirmation, enforcing matching passwords.  
- JavaScript extracts the **token from URL query parameters**.  
- If token is missing, the form is disabled with an error message.  
- On submission, the token and new password are sent to the reset password API endpoint.  
- Upon success, redirects user to login page.  
- Handles typical error cases and displays feedback.  

[00:49:33]  
UI Enhancements:  
- Adds a **“Forgot your password?” link on the login page** to easily reach the forgot password form.  
- Replaces an earlier placeholder section on the account page with a fully functional **Change Password form**, requiring current password and new password entries.  
- JavaScript handles form submission by PATCHing current and new passwords to the change password API endpoint.  
- Provides feedback on success or errors.  

[00:53:32]  
Testing the complete UI flow:  
- Starts the server and accesses the login page.  
- Clicks the forgot password link, submits an email.  
- Confirms the reset email arrives in Mailtrap.  
- Uses the reset password page to enter a new password.  
- Verifies login success with the new password.  
- Tests the change password form from user’s account page successfully.  

The tutorial notes that error validation tests were not exhaustively covered but welcome viewer feedback.  

[00:56:44]  
**Additional notes:**  
- To test token expiration, the reset token expiration setting (`reset_token_expire_minutes`) in `.env` can be temporarily reduced (e.g., 1 minute). After expiration, using that token results in an invalid/expired token error. Remember to reset to 60 minutes after testing.  
- More detailed testing and validation to be covered in future tutorials.  

[00:57:23]  
### Summary of Key Deliverables from Tutorial:  
- Installed `aiosmtplib` for async email sending.  
- Configured Mailtrap as a sandbox SMTP server for development testing.  
- Created secure hashed password reset token database model.  
- Developed three API endpoints for forgot password, reset password, and change password flows.  
- Utilized FastAPI background tasks for **non-blocking** asynchronous email sending.  
- Added front-end pages and routes to provide a user-friendly interface for password reset and password change.  

[00:58:25]  
### Next Steps Preview  
- The next tutorial will cover setting up **Postgres as a production database** and using **Alembic** for database migrations.  
- Postgres offers timezone-aware datatypes and eliminates SQLite quirks observed in this tutorial.  
- Alembic usage will help manage schema changes safely without data loss—an important step before deployment.  

[00:58:50]  
### Final Remarks  
- The video presenter invites questions in the comments, encourages liking and sharing the video, and mentions Patreon/YouTube support links.  
- Viewers are encouraged to subscribe for future tutorials.  

**Overall, this tutorial provides a comprehensive, secure, and production-like implementation of a password reset feature in a FastAPI app, emphasizing asynchronous operations, security best practices, and usability through API and UI design.**
