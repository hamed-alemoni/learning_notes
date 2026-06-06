[00:00:00]  
This video tutorial focuses on **understanding synchronous versus asynchronous programming in FastAPI**. It covers when to use async routes versus synchronous routes and includes a practical demonstration of converting an entire FastAPI application from synchronous to asynchronous. The foundation of the app has already been built to include full CRUD operations for posts and users, cascade deletions, PUT and PATCH endpoints, and proper validation. The presenter aims to optimize the existing codebase with async conversion before adding further features like routers, forms, and authentication, adopting a “polish then build” approach typical in real projects.

[00:01:04]  
**Core concepts of asynchronous programming** are introduced:  
- *Asynchronous (async) programming* allows handling multiple tasks concurrently.  
- The analogy given compares synchronous code to a Subway restaurant (one sandwich made before the next order) and asynchronous code to McDonald’s (taking orders concurrently while food is being prepared).  
- Async helps avoid waiting on external I/O-bound tasks (such as database queries, network requests, or file reads), thereby improving efficiency by doing other work during wait times.  
- Async does **not** improve CPU-bound operations (e.g., heavy calculations, image processing) because those keep the CPU busy and do not involve waiting.

**Key takeaway:** Async is beneficial mainly when dealing with I/O-bound concurrency (many simultaneous external calls), not necessarily for CPU-bound or simple fast queries where async overhead could even degrade performance.

[00:03:11]  
How **FastAPI handles sync versus async routes**:  
- Routes defined with `def` (synchronous) run in a separate thread pool managed by FastAPI, preventing them from blocking the main event loop. This means synchronous routes still allow concurrency through threading automatically.  
- Routes defined with `async def` run directly on the main event loop and are more efficient but require explicit `await` keywords for all I/O operations. Blocking I/O in `async def` routes will block the event loop, which is worse than using `def`.  
- Both sync and async routes are handled well by FastAPI, and the choice depends on route-specific behavior.

[00:04:22]  
The video starts the **conversion process to async**:  
- For the demo, the app currently uses SQLite.  
- To support async with SQLite, the package **`aiosqlite`** is installed, which serves as an async driver compatible with SQLAlchemy.  
- This mirrors other databases’ async drivers such as `psycopg` for PostgreSQL.

[00:05:30]  
**Modifications to the database module for async support include**:  
- Change imports from `sqlalchemy.ext.asyncio` for `AsyncSession`, `async_sessionmaker`, and `create_async_engine`.  
- Adjust the database URL to specify the async driver:  
  $$ \text{sqlite+aiosqlite:///path/to/db} $$  
- Create an async engine via `create_async_engine` instead of the synchronous engine.  
- Replace the session factory to use `async_sessionmaker` with configuration:  
  - Engine passed as argument  
  - `class_=AsyncSession`  
  - `expire_on_commit=False` to avoid lazy loading issues (discussed later).  
- Update the generator function that yields database sessions into an async generator, using `async with` on the async session.

[00:08:34]  
In the main app file:  
- Add imports for `asynccontextmanager` from `contextlib`, fast API’s **default async exception handlers** for HTTP and validation errors, `AsyncSession`, and SQLAlchemy ORM methods `select` and `selectinload` (used for eager loading relationships).  
- Remove custom synchronous JSON exception handling to rely on FastAPI’s default async handlers.

[00:11:02]  
**Handling database table creation asynchronously**:  
- The previous synchronous call `Base.metadata.create_all()` is removed as it cannot run with an async engine.  
- Instead, the app uses a lifespan function (an async context manager) for startup and shutdown.  
- During startup, an async connection is acquired and a synchronous `create_all` method is run inside an `engine.begin()` block, using `run_sync` to execute sync code in the async context.  
- During shutdown, the engine is cleaned up.  
- The lifespan is attached to the FastAPI app initialization.  
- This method is **idempotent**, meaning tables are only created if missing without side effects from multiple runs.

[00:13:04]  
A **critical difference between sync and async SQLAlchemy** is explained regarding **lazy loading of relationships**:  
- In synchronous SQLAlchemy, lazy loading works transparently, so accessing `post.author` automatically triggers a query to load the associated author.  
- In async SQLAlchemy, **lazy loading is not supported** because it would require running a synchronous query inside an async context (not allowed). Attempting this raises an error (e.g., "missing greenlet").  
- The solution is to use **eager loading** via **`selectinload`** or `joinedload` to explicitly load related objects in the main query. This must be done when writing queries.  
- Therefore, queries where relationships are accessed (e.g., templates displaying `post.author`) need to use eager loading.

[00:14:54]  
**Converting routes to asynchronous** routines follows a pattern demonstrated with example routes:  
- Change function definitions from `def` to `async def`.  
- Use the `AsyncSession` instead of the regular session.  
- Await all database execution commands (`await db.execute(...)`).  
- Use eager loading on relationships with `options(selectinload(Model.relationship))`.  
For example, in the home route fetching posts, eager load their authors explicitly:  
```python
stmt = select(models.Post).options(selectinload(models.Post.author))
result = await session.execute(stmt)
```

[00:16:48]  
- This pattern is consistently applied across **all routes using the database**, including user posts, creation, fetching, updating, and deletion routes.  
- Some additional notes:  
  - `db.add()` does not require `await` because it only adds objects to the session memory.  
  - `db.commit()`, `db.refresh()`, and `db.delete()` require `await` because they perform I/O operations.  
  - For refreshes after commit, the `attribute_names` parameter can be used to eager-load specific relationships (e.g., `await db.refresh(post, attribute_names=["author"])`). This avoids extra queries for related data after modifications.

[00:22:37]  
**Exception handlers update:**  
- The previous synchronous custom exception handlers returning JSON responses are removed.  
- Instead, FastAPI’s default async handlers (`http_exception_handler` and `request_validation_exception_handler`) are awaited and used for API routes (URLs starting with `/api`).  
- Custom messages for templates are retained only for non-API routes.  
- This simplifies code and provides consistent async support.

[00:25:15]  
**Testing the async conversion:**  
- The app is run using the FastAPI server after installing the dependency `"greenlet"`, which is required by SQLAlchemy’s async support but is not always installed by default.  
- After fixing this, the server starts successfully and all routes—homepage, posts, API docs, and CRUD operations—work as expected.  
- The JSON API responses confirm that eager loading works correctly, as all related author data is included along with posts without additional queries.

[00:27:08]  
**Guidance on when to use async vs sync routes:**  
- Use async when:  
  - Multiple independent I/O operations are performed.  
  - Calling external APIs.  
  - Database operations expect high concurrency.  
  - Long-running I/O tasks exist.  
- Use synchronous routes when:  
  - Operations are quick and simple.  
  - CPU-bound work like calculations or image processing is involved.  
  - Code clarity and maintainability is a priority over small performance gains.  
  - You rely on sync-only libraries.  
- Mixed models are common and supported by FastAPI — async routes can coexist with sync routes.  
- Avoid *blocking I/O* within async functions, e.g. do not use synchronous database sessions or the `requests` library in async routes (prefer async libraries like `httpx`).

**Performance note:** Async benefits become apparent under **heavy concurrent loads**, not for single, isolated requests. Premature optimization should be avoided.

[00:30:00]  
**Summary of key changes made to the app:**  
| Component                   | Change Description                                               |
|----------------------------|-----------------------------------------------------------------|
| Database engine            | Switched from `create_engine` to `create_async_engine` with `aiosqlite` driver  |
| Session factory            | Replaced synchronous `sessionmaker` with asynchronous `async_sessionmaker`     |
| Database session function  | Converted `get_db` to an async generator yielding `AsyncSession`               |
| Table creation             | Implemented async lifespan function to run `create_all` at startup and properly dispose the engine at shutdown  |
| Routes                     | Converted all routes to `async def` using `AsyncSession` and awaited DB calls  |
| Relationship loading       | Used eager loading (`selectinload`) or `attribute_names` with `refresh` to avoid lazy load errors |
| Exception handlers         | Switched to FastAPI’s default async exception handlers for HTTP and validation |
  
[00:31:17]  
**Next steps planned:**  
- Organize code into smaller modules using FastAPI’s `APIRouter`.  
- This is similar to Flask blueprints and addresses the growth of the `main.py` file as features increase.  

**Closing remarks:**  
- The tutorial provides a concrete example of using `async` and `await` in FastAPI routes effectively.  
- Comments and questions from viewers are welcomed, and likes, shares, and support via Patreon or YouTube are appreciated.  
- Future tutorials will continue to build on this solid async foundation.
