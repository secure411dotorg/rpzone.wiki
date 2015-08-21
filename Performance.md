A machine with 16 cores and 24 GB RAM:

```
~$: sh run.sh rpz
S:rpz:Thu Apr 11 10:06:55 EDT 2013
T:rpz:1:A
A:System test rpz
I:checking QNAME rewrites
I:checking IP rewrites
I:checking radix tree deletions
I:checking NSDNAME rewrites
I:checking NSIP rewrites
I:checking walled garden NSIP rewrites
I:checking policy overrides
I:checking crashes
I:checking performance with rpz
I:checking performance without rpz
I:37768 qps with rpz is 86% of 44106 qps without rpz
I:exit status: 0
R:PASS
E:rpz:Thu Apr 11 10:07:05 EDT 2013
```

***

A t1.micro AWS instance, 1 core and 256MB RAM

```
~$: sh run.sh rpz
S:rpz:Fri Mar 22 15:46:50 UTC 2013
T:rpz:1:A
A:System test rpz
I:checking QNAME rewrites
I:checking IP rewrites
I:checking radix tree deletions
I:checking NSDNAME rewrites
I:checking NSIP rewrites
I:checking walled garden NSIP rewrites
I:checking policy overrides
I:checking crashes
I:checking performance with rpz
I:checking performance without rpz
I:1060 qps with rpz is 80% of 1321 qps without rpz
I:exit status: 0
R:PASS
E:rpz:Fri Mar 22 15:47:25 UTC 2013
```