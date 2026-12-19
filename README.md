# Implementing a stack with one queue

[stacks_using_queues.c](stacks_using_queues.c) stores a stack in a fixed-capacity circular queue. To push a value, it enqueues that value and rotates the previous elements behind it.

For example, suppose the queue holds 20 followed by 10. Enqueuing 30 produces `20, 10, 30`. Two rotations leave `30, 20, 10`, so the latest value is ready to pop.

| Operation | Cost |
| --- | --- |
| Push | O(n) for n existing items |
| Pop or inspect the top | O(1) |
| Allocated storage | O(capacity) |

## Compile and run

```bash
gcc -std=c11 -Wall -Wextra stacks_using_queues.c -o stack_queue
./stack_queue
```

The example uses capacity 5, pushes 10, 20 and 30, then prints the top (30), the popped value (30) and the new top (20). The backing array is allocated once. Empty reads return −1, which is ambiguous if the stack also stores negative values.
