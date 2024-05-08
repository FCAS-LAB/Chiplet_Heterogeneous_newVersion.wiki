This page lists the TODO tasks and status.

**Software Architecture**

| Item | Priority | Status |
| ---- | ---- | ---- |
| Support more than 2 phases if one request is handled by more than one SComps. | | |
| In YAML configure file, change pre_copy to pre_cmd. | | |
| In trace and delayinfo file, flexible format for address. Flexible format for different kinds of PComps and SComps. | | |
| two delay values from the network, one for the source and the other for the destination. | | |

**Benchmark APIs**

| Item | Priority | Status |
| ---- | ---- | ---- |
| APIs fix the format of transferred data to be int64. It should be changed to void* to support all kinds of data. | | |
| A more flexible way to specify the source and the destination address. Both Benchmark APIs and Syscall. | | |
| Support the following APIs: lock/unlock/barrier. | | |

**Synchronization protocol**

| Item | Priority | Status |
| ---- | ---- | ---- |
| Unsupported commands: BARRIER, LOCK, UNLOCK, RESULT. | | |
| More flexible format for address | | |
| Use the cycle command to build up period synchronization. | | |
| SYNC for READ and WRITE should provide different times. | | |
| WRITE may need to wait for previous READ to finish. Or ping-pang buffers should be supported. | | |
| WRITE may need to wait for previous READ to finish. Or ping-pang buffers should be supported. | | |

**Imported Simulators**

| Item | Priority | Status |
| ---- | ---- | ---- |
| Add communication traffic due to inter-process communication into simulator. | | |

**Adopt Benchmark**


