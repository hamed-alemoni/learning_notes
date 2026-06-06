[00:00:00]  
This tutorial expands on a FastAPI project by completing CRUD operations. Previously, the database was set up with SQLAlchemy, along with the creation ("create") and retrieval ("read") of users and posts. Posts and users are linked via a relationship, allowing post responses to automatically include full author data, and users to show their authored posts. This video focuses on adding **update** and **delete** functionality for both users and posts, concluding with a **full CRUD API** with cascade deletion—where deleting a user also deletes their posts. Testing is done through interactive API documentation and a front-end view of the API.

[00:01:02]  
The video introduces the two primary HTTP update methods used in REST APIs:

- **PUT**: Full replacement of a resource, requiring all fields.
- **PATCH**: Partial update, where only changed fields are sent.

The presenter notes that **PATCH is generally more useful**, as clients don't need to resend unchanged data. However, both PUT and PATCH implementations are demonstrated here for learning purposes.

[00:02:03]  
To implement PATCH for posts, a new Pydantic schema named **PostUpdate** is created based on PostBase, but all fields (e.g., `title`, `content`) are made optional with `str | None` and default `None`. Validation rules remain, so if fields are provided, they must meet length constraints (e.g., title between 1 and 100 characters).

- Notably, user ID is excluded from post partial updates — ownership changes should be handled by PUT or dedicated endpoints.

[00:04:15]  
In the main application file, the new `PostUpdate` schema is imported. The PUT endpoint for post full updates (`update_post_full`) is developed based on the existing GET endpoint for retrieving single posts. Key points here:

- Method changed from GET to PUT, requiring all fields via `PostCreate` schema.
- If the post does not exist, a **404 Not Found** error is returned.
- If the **user ID is changed**, the new user’s existence is verified to return a friendlier error than a DB constraint failure.
- After validation, post fields (`title`, `content`, `user_id`) are fully replaced with the request data.
- Database commit and refresh follow, then the updated post is returned.

[00:09:26]  
Testing the PUT endpoint via interactive docs shows:

- Updating the first post’s title, content, and user ID works properly.
- Changing ownership to a different user (ID 2) is successfully supported.

[00:10:52]  
The PATCH endpoint (`update_post_partial`) is implemented next, modeled after PUT but:

- Using the `PostUpdate` schema with optional fields.
- The user ID field is excluded.
- Instead of hardcoding field updates, `post_data.model_dump(exclude_unset=True)` is used to convert the input to a dictionary of only provided fields.
- A loop with `setattr` dynamically updates only specified fields.
- Commit, refresh, and return the post after updates.

[00:15:56]  
Testing PATCH shows:

- Updating only the title field on a post without affecting other fields is possible.
- This is much more flexible than PUT, as clients send partial data only.

[00:16:34]  
Deleting posts is added next with DELETE method:

- The existing get post route is modified to create a delete route.
- Return status code is **204 No Content** (request success, no response body), so no response model.
- Post existence is checked (404 if not found).
- The post is deleted and committed.
- Authentication and ownership checks are *Not implemented yet* but planned.
- Testing confirms deletion success with a 204 code, followed by 404 for fetching the deleted post.

[00:19:06]  
An overview of HTTP status codes used in the API so far is provided for clarity:

| Status Code | Meaning                  | Usage in API                                   |
|-------------|--------------------------|-----------------------------------------------|
| 200         | OK                       | Successful GET, PUT, PATCH                     |
| 201         | Created                  | Successful POST for creating users/posts      |
| 204         | No Content               | Successful DELETE (no body returned)           |
| 400         | Bad Request              | Duplicate usernames/emails on creation         |
| 404         | Not Found                | Resource doesn't exist (users/posts)            |
| 422         | Unprocessable Entity     | Validation errors from Pydantic (invalid fields)|

This ensures consistent, standard REST API behavior, improving client app interactions.

[00:20:20]  
Updates and deletes are now added for **users**:

- A new `UserUpdate` schema is created with all fields optional:
  - Fields: `username`, `email` (validated as email), and `image_file` (string, stores profile picture filename).
  - Validation remains in place if provided.
- In main.py, this schema is imported, and a PATCH route `update_user` is added, using code snippets for brevity.
- The update logic:
  - Checks if the user exists, else 404 returned.
  - For username/email changes, queries check for duplication to return 400 if conflicts exist.
  - Only fields provided are updated manually using conditional statements (if not None).
  - Commit, refresh, and return the updated user.
- Only PATCH (partial update) is implemented for users here, as it commonly suffices.

[00:26:56]  
Before implementing user deletion, the behavior of deleting a user’s posts must be defined:

- Two options:
  1. Prevent user deletion if they have posts (safer).
  2. Use **cascade deletion** to remove user posts automatically.
  
The video opts for cascade deletion to mimic real-world apps, which warn users deletion is permanent and removes all associated data.

[00:27:30]  
In the SQLAlchemy model (`models.py`), cascade delete is configured on the User → Post relationship:

```python
posts = relationship("Post", back_populates="author", cascade="all, delete-orphan")
```

- `cascade="all, delete-orphan"` ensures:
  - On user deletion, all related posts are deleted.
  - Orphaned posts (removed without explicit delete) get cleaned up automatically.

[00:29:17]  
The DELETE endpoint for users is added, closely resembling the post delete route:

- Returns **204 No Content** on success.
- Checks user existence with 404 if missing.
- Deleting user initiates cascade delete of that user’s posts.
- Commits transaction.
- No content returned in response.
  
Testing workflow:

- Creates an additional post for user 2 (Jane Doe).
- Deletes Jane Doe user.
- Confirms user 2 no longer exists.
- Confirms all Jane Doe’s posts are deleted, only posts from remaining users persist.

[00:31:19]  
The tutorial then showcases updating user profile pictures via the `image_file` field:

- Users by default have a static default profile picture (`default.jpeg`).
- The new schema and DB store only the filename, whereas the full path is dynamically constructed in the model’s `image_path` property.
- File is manually placed in the appropriate media directory (e.g., `media/profile_pics/Corey.png`) — no upload functionality yet, but planned.
- After PATCH updating the `image_file`, the user's new profile picture becomes visible on the front-end.
- This demonstrates support for profile picture updates without requiring immediate upload functionality.

[00:34:19]  
The presenter recaps key achievements:

- **Full CRUD functionality** implemented for users and posts.
- Resources follow **REST principles** with appropriate validation, status codes, and error handling.
- Database relationships work well:
  - Posts automatically include author info.
  - Cascade deletion removes posts when their user is deleted.
- The design pattern demonstrated applies broadly to API resources.

Plans for next videos:

- Introducing **async/await** for better handling of concurrent requests.
- Explaining when to use async vs sync operations.
- Refactoring code structure by splitting routes into **API routers** for improved code organization.

The presenter invites questions and encourages engagement through likes, shares, and support via Patreon or YouTube.

---

### **Key Concepts and Takeaways:**

- **PUT vs PATCH in REST**:
  - PUT = full resource replacement (all fields required).
  - PATCH = partial update (only changed fields sent).
- **Schema design for updates**:
  - Optional fields with defaults enable partial updates.
  - Validations still apply if values provided.
- **Data validation and existence checks**:
  - Return 404 when target resource is missing.
  - Return 400 for duplicate or conflicting fields.
- **Cascade delete with SQLAlchemy**:
  - Simplifies dependent data cleanup on parent deletion.
  - Use with caution in production (inform users).
- **HTTP status codes** properly used to communicate operation results improves client usability.
- **Dynamic attribute setting via `setattr` and dict dump with exclude_unset=True** elegantly supports PATCH behavior.

---

### **Summary Table: HTTP Methods and Schemas**

| Operation      | URL Pattern               | HTTP Method | Schema              | Description                                |
|----------------|---------------------------|-------------|---------------------|--------------------------------------------|
| Create Post    | `/posts/`                 | POST        | `PostCreate`        | Create new post with all required fields   |
| Read Post      | `/posts/{post_id}`        | GET         | `PostResponse`      | Get a post with author info                 |
| Update Post Full| `/posts/{post_id}`       | PUT         | `PostCreate`        | Replace entire post (all fields required)  |
| Update Post Partial | `/posts/{post_id}`    | PATCH       | `PostUpdate`        | Partial update of fields (optional fields) |
| Delete Post    | `/posts/{post_id}`        | DELETE      | None                | Deletes post, returns 204                   |
| Create User    | `/users/`                 | POST        | `UserCreate`        | Create a user                              |
| Read User      | `/users/{user_id}`        | GET         | `UserResponse`      | Return user details                         |
| Update User Partial | `/users/{user_id}`     | PATCH       | `UserUpdate`        | Partial update (username, email, image_file) |
| Delete User    | `/users/{user_id}`        | DELETE      | None                | Deletes user and all their posts (cascade) |

---

### **Additional Notes:**

- File uploads for profile pictures are planned but currently handled manually.
- Authentication and ownership control for updating/deleting resources are *Not implemented* but anticipated.
- The tutorial heavily uses FastAPI’s interactive API docs for testing endpoints during development.
- Code structure refactor with routers is mentioned as a future enhancement.

---

This comprehensive guide offers solid foundational skills for building production-ready REST APIs with FastAPI and SQLAlchemy, focusing on proper update/delete mechanics, validation, relational integrity, and user experience consistency.
