Librcd includes its own implementation of exceptions, based on `setjmp`, and uses them frequently when it comes to threading and IO. Exceptions come with an exception type, a human-readable message, a backtrace, and sometimes other pieces of relevant information. The type can have one of a few pre-defined values (see **rcd.h** for more details):

- `exception_io`: The most common exception type. It indicates actionable failures relating to the outside world, like clients sending invalid data, syscalls failing, or being unable to open files.
- `exception_arg`: Indicates logical errors, like (release-mode) assertion failures. You should generally never try to recover from this sort of exception.
- `exception_inner_join_fail`: Thrown when joining with a fiber that's either dead, or that gets cancelled while joined.
- `exception_canceled`: Thrown at a cancellation point when the current fiber is cancelled.
- `exception_fatal`: An uncatchable exception; throwing one will immediately terminate the program.

The types are all powers of two - when catching exceptions you can bitwise-or several of them together to handle them in the same catch block. There are two predefined constants of this kind:

- `exception_desync`: Same as `exception_canceled | exception_inner_join_fail`. It is usual to have an empty catch block for this within any fiber that is expected to be cancelled, which will absorb the cancellation and immediately return to indicate successful termination.
- `exception_any`: For catching any type of exception (excluding `exception_fatal`). Use of this should generally be avoided.

The following code snippet examplifies the syntax:

```java
try {
    throw("an error occurred", exception_io);
} finally {
    DBG("finally!");
} catch(exception_io | exception_arg, e) {
    DBGE(e);
}
```

The `finally` block executes before `catch`; apart from that, semantics generally match those of other languages. Braces after `try`, `finally` and `catch` are all optional, and `finally` and `catch` blocks may appear in any order.

To throw an exception, either the macro `throw` or `throw_fwd` (for chained exceptions) is used. This calls `lwt_throw_new_exception`, which will unwind the stack until it reaches a matching `catch` block, executing `finally`s and freeing subheaps along the way. The exception message will be copied and imported into the `try` block's heap. In case of joined fibers, the *client* fiber will receive the exception; the server will be unharmed. If no exception handler can be found, the whole program will be terminated (and not just the current fiber).

To make threading less raceful, `exception_cancel` exceptions will be thrown only at cancellation points. Those are: joining another fiber, blocking on IO, and calling `lwt_yield` or `lwt_cancellation_point`.
Within an `uninterruptible` block, all cancellations - including within joined functions - are suppressed.

There is one quirk to be aware of: because the exception mechanism is based on `setjmp`, non-volatile local variables modified between `try` and `throw` are considered to have indeterminate values, and reading from them yields *undefined behavior*. (The reason for this is essentially that `longjmp` restores register state. See also section 7.13.2.1 of C99, and [this Stack Overflow question](http://stackoverflow.com/questions/7996825/why-volatile-works-for-setjmp-longjmp).) Thus, any memory that need to be accessed from within `finally`, or after a `catch`, and that may have been changed during `try`, must either be `volatile`-qualified or allocated on the heap. In practice, this case should not come up all that often, because a thrown exception indicates an inconsistent state that should not be read from.