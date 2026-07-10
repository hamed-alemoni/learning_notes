# Rust Ownership Explained

Ownership is **the core concept of Rust**. It is what allows Rust to guarantee memory safety without needing a garbage collector.

---

# Think of Ownership Like Owning a Notebook

Imagine you own a notebook. There are only three things you can do with it:

1. Own it.
2. Lend it to someone.
3. Give it away.

Rust treats memory in exactly the same way.

---

# Rule 1: Every Value Has One Owner

```rust
let name = String::from("Hamed");
```

```
name
 │
 ▼
+---------+
| "Hamed" |
+---------+
```

The variable `name` owns the `String`.

When `name` goes out of scope:

```rust
{
    let name = String::from("Hamed");
} // Memory is automatically freed here.
```

Rust automatically frees the memory. You never need to manually call `free()`.

---

# Rule 2: There Can Only Be One Owner

Consider this code:

```rust
let name1 = String::from("Hamed");
let name2 = name1;
```

Many beginners expect this to copy the string.

It does **not**.

Instead, ownership **moves**.

Before:

```
name1
 │
 ▼
"Hamed"
```

After:

```
name1    name2
  X        │
           ▼
        "Hamed"
```

`name1` is now invalid.

Trying to use it:

```rust
println!("{}", name1);
```

produces a compiler error because ownership has already moved to `name2`.

---

# Why Doesn't Rust Copy?

Imagine the string is **1 GB**.

Copying that data every time you assign it to another variable would be expensive.

Instead, Rust simply transfers ownership.

---

# Creating a Real Copy

If you actually want another copy of the data:

```rust
let name1 = String::from("Hamed");
let name2 = name1.clone();
```

Memory now looks like:

```
name1 ---> "Hamed"

name2 ---> "Hamed"
```

Both variables own separate strings.

---

# Primitive Types Are Different

```rust
let x = 5;
let y = x;
```

Both variables are valid.

```
x = 5
y = 5
```

This works because integers implement the `Copy` trait.

Other `Copy` types include:

* `bool`
* `char`
* `u8`
* `u32`
* `i32`
* `f64`

These values are small, so copying them is inexpensive.

---

# Strings Are Not Copy

```rust
let s1 = String::from("abc");
let s2 = s1;
```

Ownership moves.

---

# Ownership and Functions

Suppose we have:

```rust
fn print_name(name: String) {
    println!("{}", name);
}
```

Calling it like this:

```rust
let name = String::from("Hamed");

print_name(name);
```

moves ownership into the function.

Inside the function:

```
print_name
     │
     ▼
"Hamed"
```

After the function returns:

```
name
 X
```

`name` is no longer valid.

This code will not compile:

```rust
println!("{}", name);
```

---

# Borrowing

Instead of giving ownership away, you can **borrow** the value.

```rust
fn print_name(name: &String) {
    println!("{}", name);
}
```

Notice the `&`.

Now:

```rust
let name = String::from("Hamed");

print_name(&name);

println!("{}", name);
```

works perfectly.

Ownership never changed.

```
name
 │
 ▼
"Hamed"

print_name
    │
    └──── borrows it
```

---

# Mutable Borrowing

If a function needs to modify a value, borrow it mutably.

```rust
fn add_world(s: &mut String) {
    s.push_str(" World");
}
```

Usage:

```rust
let mut text = String::from("Hello");

add_world(&mut text);

println!("{}", text);
```

Output:

```
Hello World
```

---

# Why Only One Mutable Borrow?

Imagine two people trying to write in the same notebook at the same time.

Chaos.

Rust prevents this.

The following code is illegal:

```rust
let mut s = String::from("abc");

let a = &mut s;
let b = &mut s;
```

Rust allows only **one mutable reference** at a time.

---

# Multiple Immutable Borrows Are Fine

Reading simultaneously is safe.

```rust
let s = String::from("abc");

let a = &s;
let b = &s;
let c = &s;
```

All three references can read from the string.

---

# Mixing Mutable and Immutable Borrows Is Not Allowed

```rust
let mut s = String::from("abc");

let a = &s;

let b = &mut s;
```

This is illegal.

Rust does not allow reading and writing to the same value at the same time.

---

# Ownership in the Student Management Project

Suppose you have:

```rust
let mut students: Vec<Student> = Vec::new();

let student = Student::add();

students.push(student);
```

Ownership moves into the vector.

Before:

```
student
   │
   ▼
Student
```

After:

```
students
    │
    ▼
Student

student
  X
```

The vector now owns the `Student`.

Trying to use `student` again will result in a compiler error.

---

# The Three Golden Rules of Ownership

1. Every value has exactly **one owner**.
2. When the owner goes out of scope, the value is automatically **dropped**.
3. Ownership can **move**, or you can **borrow** a value instead of moving it.

---

# Summary Table

| Concept                   | Meaning                                                                |
| ------------------------- | ---------------------------------------------------------------------- |
| Ownership                 | A value has exactly one owner.                                         |
| Move                      | Ownership is transferred to another variable or function.              |
| Clone                     | Creates a deep copy of the value.                                      |
| Borrow (`&T`)             | Temporarily read a value without taking ownership.                     |
| Mutable Borrow (`&mut T`) | Temporarily modify a value without taking ownership.                   |
| Copy                      | Small types (like integers) are copied automatically instead of moved. |

