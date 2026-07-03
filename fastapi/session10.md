[00:00:00]  
### Summary of Authorization Implementation in FastAPI

- The tutorial begins by highlighting the **transition from authentication to authorization**. While the previous video set up authentication—registration, login, token issuance, and a `/me` endpoint—the system was not yet restricting actions based on authenticated users.
- Currently, the front end hardcodes user IDs (e.g., user ID = 1), and API endpoints allow any user ID to be submitted on post creation, enabling unauthorized access.
- The goal is to use the authentication tokens to **secure routes** so that only the authenticated user can create, update, or delete their own content.

---

[00:00:58]  
### Existing Problem and Plan

- The `postCreate` schema currently accepts a user ID from the client. This allows potentially malicious users to create posts on behalf of any user by manipulating the user ID.
- The plan is to:
  - Remove the user ID from client input entirely.
  - Extract the user ID from the **validated JWT token on the server**, which is trusted.
  - Implement a reusable **`get_current_user` dependency** to retrieve the authenticated user from the token.
  - Replace hard-coded user IDs in the front end with authentication-based data.
  - Add **ownership checks** ensuring users can update or delete only their own posts.
  - Create an **account page** for profile management.

---

[00:02:01]  
### Refactoring the `postCreate` Schema and Authentication Checks

- The insecure design: user ID passed in from the request body.
- Solution: rely on token for authenticated user identity.
- Tokens are issued and signed by the server, ensuring trustworthiness.
- The new approach removes the user ID field from the `postCreate` schema; only `title` and `content` remain.

---

[00:02:32]  
### Building the `get_current_user` Dependency

- Located in the backend’s `o.py` file.
- Previous utilities include:
  - `verify_access_token()` that validates a token and returns a user ID or `None` if invalid.
  - OAuth2 scheme to extract the token from the Authorization header.
- The new dependency combines these to:
  1. Extract and verify the token.
  2. Convert the string user ID from the token into an integer.
  3. Query the database to retrieve the full user object.
  4. Raise HTTP 401 Unauthorized exceptions if the token is invalid, conversion fails, or user is not found.
  5. Return the full user object upon success.
- This dependency **replaces repetitive token verification code** in routes, enabling easy reuse.

---

[00:05:45]  
### Code Explanation and Type Hinting

- Added imports for handling dependencies, HTTP exceptions, status codes, SQLAlchemy's async session and select, and database models.
- Introduced a **type alias `CurrentUser`** using Python’s `Annotated` type hint:
  
  $$\text{CurrentUser} = \text{Annotated}[models.User, \text{Depends}(\text{get_current_user})]$$
  
- This alias simplifies route signatures by explicitly signaling that the parameter is a fully authenticated user resolved via the dependency.

---

[00:07:34]  
### Update `postCreate` Schema

- Post creation schema now inherits from `PostBase` (title and content only).
- Client no longer supplies user ID.
- Server assigns the author based on the authenticated user retrieved from the token.
- **Significantly improves security by preventing user spoofing.**

---

[00:08:09]  
### Securing Post Routes: Create, Update, Delete

- Imported the `current_user` dependency into the posts router.
- In the **create post** route:
  - Added a `current_user: CurrentUser` parameter to require authentication.
  - Removed manual user verification logic.
  - Used the `current_user.id` as the author for the new post.
- For **update post (full and partial) and delete post** routes:
  - Added `current_user` as a parameter.
  - Removed previous user verification code.
  - Added **ownership checks**:

  ```python
  if post.user_id != current_user.id:
      raise HTTPException(status_code=403, detail="Not authorized to update/delete this post")
  ```

- Differentiated HTTP errors:
  - `401 Unauthorized` when user is not authenticated (missing/invalid token).
  - `403 Forbidden` when user is authenticated but lacks permission.
- Deleted unnecessary user ID update logic in post update.
- These steps **enforce that users can only mutate their own content**.

---

[00:12:23]  
### Refactoring User Routes for Authorization

- Imported and replaced authentication logic with the `current_user` dependency.
- Example: **`/me` endpoint**, previously ~30 lines to extract and verify token and load user, was simplified to:

  ```python
  async def get_me(user: CurrentUser):
      return user
  ```

- For **user update** and **delete user** routes:
  - Added `current_user` dependency.
  - Added ownership checks similar to posts.
  - Enforced that users can only update or delete their own accounts.
- Possibility to extend authorization with roles (e.g., admin) is acknowledged but left for future enhancements.

---

[00:16:26]  
### Testing Authorization and Route Protection

- Deleted and recreated the database to start fresh.
- Verified protected routes:
  - Post creation without a valid token returns `401 Unauthorized`.
  - Created a valid user and logged in using email (per prior video).
  - Successfully created a post without needing to submit user ID explicitly.
- Logged in as another user and attempted to update the first user's post:
  - Received a `403 Forbidden` error, reflecting correct ownership enforcement.
- Backend API is tested rigorously and confirmed working before front-end integration.

---

[00:20:15]  
### Front-End Updates for Authorization

- Updated layout template to replace hard-coded username and logout button with a single **account button** showing the username dynamically via JavaScript.
- Logout functionality moved to the account page.
- Introduced JavaScript logic for:
  - Checking authentication status using stored JWT token.
  - Sending `Authorization: Bearer <token>` header on API requests.
- Updated create post form JS handler:
  - Added token presence check with redirect to login.
  - Removed hard-coded user ID header.
  - Added authorization header to fetch requests.
  - Implemented handling for `401 Unauthorized` responses — redirecting to login.
- Modified post template:
  - Removed server-side conditional rendering for edit/delete buttons.
  - Added wrapper div hidden by default.
  - Used JavaScript to dynamically show/hide edit and delete buttons based on ownership (matched via `postUserId` and current user).
- Added centralized ownership check function and error handling for `401` and `403` API errors in the front end.
- These changes ensure **front-end UI and API requests properly respect authentication and authorization**.

---

[00:28:32]  
### Adding an Account Page for Profile Management

- Created a new route for `/account` page:
  - Marked `include_in_schema=False` so it’s not part of the public API.
  - Serves a dedicated HTML template `account.html`.
- Important design note:
  - The token is stored in browser local storage and **not sent automatically on normal page requests**, so the backend cannot verify login on the initial server-side render.
  - Instead, **JavaScript on the front end checks for login status on page load and redirects to login if not authenticated**.
  - This provides UX convenience but is **not real security**.
  - Real security is enforced on backend API endpoints which require the token.
- Account page template includes:
  - Profile display: username, email, and placeholders for profile picture and password updates.
  - Logout button.
  - A "danger zone" for account deletion, with confirmation popup.

---

[00:30:54]  
### Account Page Client-Side Logic

- JavaScript fetches `/me` endpoint using the `current_user` dependency and populates profile fields.
- Redirects to login if not authenticated.
- Update profile handler sends PATCH request with authorization header.
- On successful updates, clears user cache to refresh UI.
- Delete account handler sends DELETE request, clears token, and redirects home upon success.
- Implements thorough error handling for a smooth user experience.

---

[00:32:21]  
### End-to-End Testing of Complete System

- Fresh database created and server restarted.
- Front-end workflow tested:
  - New user registration → login → post creation.
  - Post is shown with correct author.
  - Post editing and deletion respects ownership rules.
  - Account page displays and allows profile updating and logout.
- Multiple users tested, verifying that unauthorized users cannot edit/delete posts owned by others.
- Account deletion tested; deleting a user deletes the user’s posts and logs the user out.
- All routes and UI elements work as expected with proper authorization.

---

[00:36:21]  
### Final Recap and Key Outcomes

- Built a full **authorization layer** on top of previous authentication:
  - Created a reusable `get_current_user` dependency extracting authenticated user from JWT token.
  - Removed all hard-coded user IDs from schemas and the front end, shifting user identification to token-based authentication.
  - Added **ownership checks** to ensure users can only modify their own posts or accounts.
  - Updated front-end code to send authorization headers and dynamically reflect authentication state.
- The system now provides **real security on routes** and enforces access control.
- This structure resembles a typical **production-ready application**’s security model.
- Mentioned plans for next steps: *file uploads*, *profile pictures*, and *image processing* using Pillow.

---

### Key Insights

- **Authentication alone does not secure an application; authorization is critical to protect operations on resources.**
- **Reusing dependencies in FastAPI can greatly simplify route security and reduce code duplication.**
- **Differentiating HTTP 401 (unauthenticated) and 403 (unauthorized) errors provides clarity for clients on the cause of access denial.**
- The front-end must coordinate with backend authorization by sending JWTs in headers, managing token expiration, and updating UI correspondingly.
- Front-end rendering with JWT in local storage requires client-side logic for route protection, which is complementary to but not a substitute for backend enforcement.

---

### Summary Table: HTTP Status Codes Used

| Status Code | Meaning                   | Used When                  | Notes                               |
|-------------|---------------------------|----------------------------|-----------------------------------|
| 401         | Unauthorized              | Missing or invalid token    | User not authenticated            |
| 403         | Forbidden                 | Valid token, no permission  | User authenticated but unauthorized to act on resource |

---

### Summary Table: Major Backend Components

| Component               | Purpose                                | Location/File        | Notes                                    |
|------------------------|---------------------------------------|---------------------|-----------------------------------------|
| `verify_access_token()` | Validates JWT and extracts user ID    | `o.py`               | Returns user ID or `None`                |
| `get_current_user`      | Dependency extracting full user object | `o.py`               | Raises HTTP errors if token invalid/user missing |
| `CurrentUser` alias     | Type hinting for routes requiring user | `o.py`               | Simplifies route signatures              |
| Post Routes            | Enforce ownership on create/update/delete | `routers/posts.py`   | Uses `current_user`; checks ownership    |
| User Routes            | Enforce ownership on update/delete user profile | `routers/users.py`   | Uses `current_user`; checks ownership    |
| `/me` endpoint          | Returns current user profile           | `routers/users.py`   | Simplified to just return `current_user`|

---

### Summary Table: Front-End Changes

| Change                      | Purpose                                   | Details                                  |
|-----------------------------|-------------------------------------------|-----------------------------------------|
| Navbar                      | Show username dynamically and account link | Removed logout button from navbar, moved logout to account page |
| Create Post form            | Send auth token, remove hard-coded user ID | Add Authorization header `Bearer <token>`, redirect on no token |
| Post Page Buttons           | Show edit/delete only to post owners       | Hide buttons by default, JS checks ownership before displaying |
| Account Page                | Profile management UI                       | Uses `/me` API to fetch current user; handles update and delete |
| Error Handling in JS        | Respond properly to 401 and 403             | Redirect to login on 401, show error modal on 403                |

---

### Final Remarks

- The tutorial successfully implements full **authentication and authorization with FastAPI and a JWT token-based approach**, integrating it with a frontend using JavaScript-driven UI updates.
- The demonstrable security improvements ensure **only authorized users can modify their content**, a key requirement for any multi-user web application.
- The approach and code structure are modular and extensible, allowing future features like role-based access control, admin capabilities, and file uploads.
- This video provides a comprehensive blueprint for protecting API routes properly in FastAPI.
