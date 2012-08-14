This document is intended to be read by people who are capable of Java programming.

Replacing the execution context of Arden2ByteCode means providing a class that serves as information gateway to the "outer world" of a Medical Logic Module. Thus, via an execution context, you can integrate Arden2ByteCode into your data infrastructure.

Any execution context should be a subclass of the abstract class `arden.runtime.ExecutionContext`. Also a class `arden.runtime.BaseExecutionContext` exists, providing a simple implementation of the call statement.

The following methods of `arden.runtime.ExecutionContext` may be overridden:

* `public DatabaseQuery createQuery(String mapping)`  
  This method 