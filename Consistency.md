# [Consistency Model](https://leetcode.com/explore/featured/card/system-design-for-interviews-and-beyond/722/how-to-define-system-requirements/4746/)
![image](https://github.com/user-attachments/assets/aa980f4d-b1c6-4cbb-9a7c-b37b25426ea2)

## Linearizability
After update completes, all clients read get the updated data

* bank, e-commerce, booking system, distributed locks
* request very slow
* contradict to availability
* C in [CAP](https://github.com/JangoBoogaloo/SystemDesign/wiki/CAP-Theorem) stands for linearizability

## Eventual Consistency
Eventually all reads will get latest update data

* `inconsistency window` is typically small (sub-second)
* request very fast
* No sacrifice availability
* example: DNS

### Problem
* Data might `show or miss`: depends on request served by different replicate
* Data in `wrong order`: copy in different order

## Monotonic Reads

## Read-Your-Writes

## Consistent Prefix Reads