## Q1: Error "undefined vtable for a new class" in building process 

ANS: Be sure to do the following 

- Implement all virtual functions defined in the base class
- Make sure the base class destructor is virtual
- Implement the destructor in your new class

REF: https://groups.google.com/forum/#!topic/ns-3-users/s83PxMawxGI


## Q2: "Error while loading shared libraries" in eclipse

ANS: In debug configuration, we need to set the environment variable,
such as: 
```
${workspace_loc:/ns3-sim}/ns-allinone-3.26/ns-3.26/build
```
REF: https://www.nsnam.org/wiki/HOWTO_configure_Eclipse_with_ns-3

REF: https://groups.google.com/forum/#!topic/ns-3-users/iIQUPoJlYMI

## Q3: Error "expected class-name before ‘{’ token"

REF: https://stackoverflow.com/questions/5319906/error-expected-class-name-before-token

## Q4: Program terminates abruptly (exit 1)

ANS: Remember to initialize every class member, especially pointers

## Q5: Assert fails at Buffer::Iterator::Next - "NS_ASSERT(m_current + delta <= m_dataEnd)" (Line 858 in Buffer.h)

ANS: Cannot have packets with 0 byte payload

## Q6: Why backoff numbers not decremented correctly?

ANS: In Dcf-manager.cc, the decrement is calculated using "round to lower", instead of "round to nearest integer".
For example, 8.999us is not viewed as 1 slot in the original code.

## Q7: Why exit value -1 (SIGSEGV)?

ANS: It turns out that the in "RT-Scheduler::StartSchedulingTransmissionsNow()", we need to do DecrementPacketCount(1) first and then EnqueueOnePacket() later. Otherwise, the scheduling process will become an infinite loop.