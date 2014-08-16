Librcd includes its own implementation of exceptions, based on `setjmp`, and uses them frequently when it comes to threading and IO. Exceptions come with an exception type, a human-readable message, a backtrace, and sometimes other pieces of relevant information. The type can have one of a few pre-defined values (see *rcd.h* for more details):

- `exception_arg`: indicates logical errors, like assertion failures.
- `exception_io`: failures relating to the outside world, like clients sending invalid data, syscalls failing, or being unable to open files.
- `exception_inner_join_fail`: thrown when joining with a fiber that's either dead, or dies while joined.
- `exception_canceled`: thrown at a synchronization point when the current fiber is cancelled.
- `exception_fatal`: an uncatchable exception; throwing one will terminate the program.

The types are all powers of two - when catching exceptions you can bitwise-or several of them together to handle them in the same catch block. There are two predefined constants of this kind:

- `exception_desync`: same as `exception_canceled | exception_inner_join_fail`. It is usual to have an empty catch block for this within any fiber that is expected to be cancelled, which absorbs the cancellation and immediately returns to indicate successful termination.
- `exception_any`: for catching any type of exception (excluding exception_fatal). Use of this should generally be avoided.

The following example examplifies the syntax:

```java
try {
    throw(exception_io, "an error occurred");
} finally {
    DBG("finally!");
} catch(exception_io | exception_arg, e) {
    DBGE(e);
}
```

The `finally` block executes before `catch`; apart from that, semantics generally match that of other languages. Braces after `try`, `finally` and `catch` are all optional.

TODO volatile / heap memory, throw/throw_fwd/etc., memory ownership, don't depend on state when an exception is thrown, uninterruptible, synchronization points.