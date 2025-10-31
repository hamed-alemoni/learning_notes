# 🐍 Pydantic — Concepts, Features, and Best Practices

Pydantic is a Python library for **data validation and settings management** using Python type hints.
It ensures that the data conforms to the specified schema — converting and validating inputs automatically.

---

## ⚙️ Pydantic v1 vs v2

| Feature               | Pydantic v1                                | Pydantic v2                                               |
| --------------------- | ------------------------------------------ | --------------------------------------------------------- |
| **Validation Engine** | Custom implementation                      | Built on **`pydantic-core`** (Rust-based, faster & safer) |
| **Serialization**     | `.dict()` and `.json()`                    | `.model_dump()` and `.model_dump_json()`                  |
| **Configuration**     | `class Config`                             | `ConfigDict`                                              |
| **Validation Hooks**  | `@validator`, `@root_validator`            | `@field_validator`, `@model_validator`                    |
| **Computed Fields**   | Custom properties                          | Built-in `@computed_field` decorator                      |
| **Re-validation**     | Re-validation done on access in some cases | **No re-validation** by default (faster)                  |
| **Performance**       | Slower                                     | ~10x faster due to Rust core                              |

---

## 📤 Serialization Methods

### `model_dump()`

* Returns the model data as a **Python dictionary**.
* Supports arguments like:

  ```python
  include, exclude, by_alias, exclude_unset, exclude_defaults, exclude_none
  ```

### `model_dump_json()`

* Similar to `model_dump()` but returns a **JSON string**.

---

## 🚫 No Revalidation by Default

* In Pydantic v2, when data is assigned to a model field, it is **not automatically revalidated** unless `validate_assignment=True` is set in `ConfigDict`.
* This improves performance but requires you to explicitly enable revalidation if needed.

---

## ❗ ValidationError

* Raised when model initialization or validation fails.
* Contains details about which fields failed and why.

```python
from pydantic import BaseModel, ValidationError

class User(BaseModel):
    age: int

try:
    User(age="abc")
except ValidationError as e:
    print(e)
```

---

## 🔄 Automatic Type Conversion

Pydantic attempts to **coerce types** where possible.

Example:

```python
class User(BaseModel):
    age: int

user = User(age="25")  # ✅ converts str -> int
```

If conversion isn’t possible → `ValidationError`.

---

## ⚙️ `ConfigDict` Example

```python
from pydantic import BaseModel, ConfigDict

class Example(BaseModel):
    model_config = ConfigDict(
        populate_by_name=True,  # allow alias population
        strict=True,            # disallow coercion
        extra="allow",          # allow unknown fields
        frozen=True,            # make model immutable
        validate_assignment=True  # revalidate on assignment
    )
```

---

## 🧩 Fields and `Annotated`

### `Field()` Function

Used to define metadata, validation constraints, and defaults.

```python
from pydantic import BaseModel, Field
from typing import Annotated
from functools import partial

class Product(BaseModel):
    name: Annotated[str, Field(min_length=3, max_length=50)]
    price: Annotated[float, Field(ge=0)]
    tags: list[str] = Field(default_factory=list)
```

* `default_factory`: can take `list`, `lambda`, or `partial()`
* Supports validation keywords:
  `pattern`, `ge`, `gt`, `le`, `lt`, `min_length`, `max_length`, etc.

---

## 💌 Useful Built-in Types

| Type                           | Description                             |
| ------------------------------ | --------------------------------------- |
| `EmailStr` (`pydantic[email]`) | Validates email format                  |
| `HttpUrl`                      | Ensures valid HTTP/HTTPS URL            |
| `SecretStr`                    | Masks sensitive values (e.g. passwords) |
| `ValidationError`              | Raised on validation failure            |
| `ValidationInfo`               | Passed into validators for context      |

---

## 🧮 Validators and Computed Fields

### `@computed_field`

Defines a **read-only derived field**.

```python
from pydantic import BaseModel, computed_field

class User(BaseModel):
    first: str
    last: str

    @computed_field
    @property
    def full_name(self) -> str:
        return f"{self.first} {self.last}"
```

---

### `@field_validator`

Used to validate or modify individual fields.

```python
from pydantic import BaseModel, field_validator

class User(BaseModel):
    username: str

    @field_validator("username")
    def no_spaces(cls, v):
        if " " in v:
            raise ValueError("Username cannot contain spaces")
        return v
```

---

### `@model_validator`

Used to validate **entire model** after initialization.

```python
from pydantic import BaseModel, model_validator

class User(BaseModel):
    password: str
    confirm_password: str

    @model_validator(mode="after")
    def check_passwords(self):
        if self.password != self.confirm_password:
            raise ValueError("Passwords do not match")
        return self
```

---

## 🧩 Validation Methods

### `model_validate()`

Validates and constructs a model from a Python object.

```python
model = User.model_validate(data, include={'name'}, exclude={'id'})
```

### `model_validate_json()`

Same as above, but expects JSON string input.

---

## ✅ Best Practices for Validators

1. **Always return the value** if not modifying it, or **raise an error**.
2. Use `ValueError` for validation issues — Pydantic will handle and reformat it.
3. If you’re raising an error, **do not mutate** the value first.

Bad:

```python
v = v.lower()
if invalid(v):
    raise ValueError("Invalid value")
return v
```

Good:

```python
if invalid(v):
    raise ValueError("Invalid value")
return v.lower()
```

---

## 🧱 Framework Integrations

* **FastAPI** — uses Pydantic models for **request parsing and response validation**.
* **SQLModel** — built on top of SQLAlchemy and **uses Pydantic** for data validation and serialization.

---

# ✅ Summary

| Concept                                      | Description                                    |
| -------------------------------------------- | ---------------------------------------------- |
| `model_dump()`                               | Export model as dict                           |
| `model_dump_json()`                          | Export model as JSON                           |
| `ConfigDict`                                 | Central configuration replacement for `Config` |
| `Field`                                      | Field definition and constraints               |
| `Annotated`                                  | Combines typing and field metadata             |
| `@field_validator`                           | Field-level validation                         |
| `@model_validator`                           | Model-level validation                         |
| `@computed_field`                            | Derived read-only fields                       |
| `model_validate()` / `model_validate_json()` | Manual validation entry points                 |
| Used in                                      | `FastAPI`, `SQLModel`                          |

---


for more details you can watch this video on youtube:
https://www.youtube.com/watch?v=M81pfi64eeM&t=1207s

for more example you can see these snippet of codes:
https://gist.github.com/CoreyMSchafer/26fbfae9fb2ad293cc431530e8932855
