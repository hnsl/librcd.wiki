Librcd includes its own implementation of exceptions, based on `setjmp`, and uses them frequently when it comes to threading and IO. Ignoring some details, exceptions can be said to come in a few different kinds (see *rcd.h* for more):

- `exception_arg`: indicates logical errors, like assertion failures.
- `exception_io`: failures relating to the outside world, like clients sending invalid data, syscalls failing, or being unable to open files.
- `exception_inner_join_fail`: happens when joining with a fiber that's either dead, or dies during the join.
- `exception_any`: any exception type (this should generally be avoided, for obvious reasons).

TODO:
- exception_canceled
- exception_cancel_source
- exception_desync
- exception_fatal

TODO volatile / heap memory, try-finally-catch, throw/throw_fwd/etc., memory ownership, don't depend on state when an exception is thrown, uninterruptible, synchronization points.