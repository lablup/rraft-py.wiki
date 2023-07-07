## What is RefMutContainer?

This section explain how `RefMutOwner` and `RefMutContainer` types work, focusing on the events that occur when a few lines of example code are executed in Python. I will use the `Config` type as an example to illustrate this concept.

In the Python code, an object of `Config` type is created, and three references are generated from that object. The `Config` type is owned by the `Py_Config_Owner` type, and the reference types are owned by the `Py_Config_Ref` type.

The references to `Py_Config_Ref` are stored in a hash table, which is owned by `Py_Config_Owner`.

The ownership of `Config` lies with `Py_Config_Owner`, and when `cfg` is dropped, it invalidates all references by traversing the hash table.

In this diagram, the blue arrows represent strong references that ensure atomic access, while the red arrows represent weak cross-references that also guarantee atomic access.

![](https://github.com/lablup/rraft-py/assets/18283033/ea3c0915-bb6c-4135-bbcf-1136f378a31f)

## The memory management model of `PyO3` and the relationship with `RefMutContainer`

In the previous section, I assumed that references are managed only in Rust. However, the issue of how to handle references is actually more complex. We can categorize various smart pointer types used internally by `pyo3` for reference management into *two groups*.

This slide explain the smart pointers provided from `pyo3` for reference management and how `RefMutContainer` extends them.

The diagram in this section represents the relationship between the smart pointer types used by pyo3 for reference management, based on my understanding.

`pyo3` provides both smart pointer types bound to the *Global Interpreter Lock (GIL)* for memory management and pointer types **independent of the GIL**.

The smart pointer types bound to the GIL, which are located at the top, are `PyRef` and `PyRefMut`. They are wrappers around `PyCell`, which internally contains a Rust type compatible with Python FFI called `PyTypeObject`. As the name suggests, it provides internal mutability patterns similar to `RefCell`.

The pointer types **independent of the GIL** are represented by `Py` at the bottom. `Py<T>` may resemble `Arc`, but it is implemented in pyo3 using `GILPool` and operates by acquiring the GIL and creating data on the Python heap.

Here, a **GIL-independent pointer** implies that the lifetime of this reference can be longer than the lifetime of the GIL. It is designed to make the pyo3 API more flexible.

The `pymethods` are designed to accept only reference types as arguments, allowing both `PyRef` types at the top and `Py` types at the bottom of the image.

Similarly, `rraft-py` implements bindings for both types of references for each reference type. Since I'm not expert about the internal workings of pyo3, I recommend referring to the pyo3 documentation and source code for more details.

![](https://github.com/lablup/rraft-py/assets/18283033/a030b200-7e9a-4cad-a61b-2d59e7754071)

