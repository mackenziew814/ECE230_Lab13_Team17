# Number Theory: Addition

In this lab, you’ve learned about One Hot and Binary state machines and how to build them.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Questions

### Compare and contrast One Hot and Binary encodings
For One Hot encodings, you need N number of D Flip Flops because each state needs their own. When the
state is asserted, the machine is in that state. Binary encoding only uses log2(n) number of D Flip Flops,
making it more memory efficient. This is because each state can be constructed of a string of bits rather 
than just a singular bit. 

### Which method did your team find easier, and why?
Our team found the One Hot method because it was easier to implement. The Binary encoding required analyzation
of K-maps and in-depth analysis of the provided truth table where as the One Hot method only required us to 
create more D Flip Flops and minimal analysis of the truth table to calculate the binary algebra for each state.

### In what conditions would you have to use one over the other? Think about resource utilization on the FPGA.
We would want to use One Hot encoidng when there are few states, and our system needs to be quick. We would 
want to use Binary encoding when there are many states, and it's ok if our system is slower. 
