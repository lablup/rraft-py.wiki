## Reference type implementation

I will now explain how RefMutOwner and RefMutContainer types work, focusing on the events that occur when a few lines of example code are executed in Python. I will use the Config type as an example to illustrate this concept.

In the Python code, an object of type Config is created, and three references are generated from that object.

The Config type is owned by the Py_Config_Owner type, and the reference types are owned by the Py_Config_Ref type.

The references to Py_Config_Ref are stored in a hash table, which is owned by Py_Config_Owner.

The ownership of Config lies with Py_Config_Owner, and when cfg is dropped, it invalidates all references by traversing the hash table.

In this diagram, the blue arrows represent strong references that ensure atomic access, while the red arrows represent weak cross-references that also guarantee atomic access.

I hope this diagram provides a good understanding of the functioning of RefMutContainer.

![](https://github.com/lablup/rraft-py/assets/18283033/ea3c0915-bb6c-4135-bbcf-1136f378a31f)

## Who Owns the Reference?

In the previous picture, I assumed that references are managed only in Rust. However, the issue of how to handle references is actually more complex.

We can categorize various smart pointer types used internally by pyo3 for reference management into two groups.

In this slide, I will discuss the smart pointer types used internally by pyo3 for reference management and how RefMutContainer extends them.

The diagram in this slide represents the relationship between the smart pointer types used by pyo3 for reference management, based on my understanding.

Please note that I may have missed some parts or the diagram may be incomplete or inaccurate, as I haven't closely examined the pyo3 code.

However, I believe it's essential to briefly explain how ownership of references is managed through Python's reference counting and Rust's borrow checker.

This explanation will help illustrate how the memory management differences between the two languages are overcome. Therefore, I prepared this diagram.

pyo3 provides both smart pointer types bound to the Global Interpreter Lock (GIL) for memory management and pointer types independent of the GIL.

The smart pointer types bound to the GIL, which are located at the top, are PyRef and PyRefMut. They are wrappers around PyCell, which internally contains a Rust type compatible with Python FFI called `PyTypeObject`.

As the name suggests, it provides internal mutability patterns similar to RefCell.

The pointer types independent of the GIL are represented by Py at the bottom. `Py<T>` may resemble `Arc`, but it is implemented in pyo3 using `GILPool` and operates by acquiring the GIL and creating data on the Python heap.

Here, a GIL-independent pointer implies that the lifetime of this reference can be longer than the lifetime of the GIL. It is designed to make the pyo3 API more flexible.

The pymethods are designed to accept only reference types as arguments, allowing both PyRef types at the top and Py types at the bottom.

Similarly, rraft-py implements bindings for both types of references for each reference type. However, when implementing, I followed the implementation of the RefMutContainer in the tokenizer package rather than having a complete understanding of these concepts.

I believe that treating these two types as a union through an Enum concept has helped simplify the code.

Since I may not have accurate information about the internal workings of pyo3, I recommend referring to the pyo3 documentation and source code for more detailed information.

![](https://github.com/lablup/rraft-py/assets/18283033/a3abe3c0-4327-4d4b-b4cb-9b7327129b6b)
