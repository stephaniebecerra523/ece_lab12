# Number Theory: Addition

In this lab, you’ve learned about One Hot and Binary state machines and how to build them.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Name
Stephanie Becerra, Gabi Zachos

## Summary
In this lab, we implemented a five-state machine using One Hot and Binary encoding. We used K-Maps and state tables to determine the logic for both implementations.

## Lab Questions

### Compare and contrast One Hot and Binary encodings
- One Hot uses one flip flop per state, while Binary uses fewer flip flops but requires more complex logic. Both produce the same output and state transitions.

### Which method did your team find easier, and why?
- One Hot was easier because each state had its own flip flop, making the next-state logic simpler.

### In what conditions would you have to use one over the other? Think about resource utilization on the FPGA.
- One Hot is preferred when plenty of flip flops are available and simpler logic is needed. Binary is preferred when conserving flip flops is more important.
