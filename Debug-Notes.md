Q1: Error "undefined vtable for a new class" in building process 

ANS: Be sure to do the following 

- Implement all virtual functions defined in the base class
- Make sure the base class destructor is virtual
- Implement the destructor in your new class

REF: https://groups.google.com/forum/#!topic/ns-3-users/s83PxMawxGI