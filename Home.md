# Operating Systems Project 1
### Created by: Karly DiSanto and Alex Giaquinto

Overview: <br/>
In this project we are creating a schedule simulator in C++. Our simulator contain four processors (P1, P2, P3, P4) that will schedule 40 processes with different runtime requirements. The requirements involve service time and memory, which will both be assigned based on one of the four scenarios provided. These scenarios become more complex as one is completed. They speed and memory constraints are either identical or divided up uniquely amongst the processors. 

The four scenarios are described below. <br/>

1. All four processors are identical with a speed of 3GHz and a memory capacity of 8GB. <br/>
2. All four processors have identical speeds, 3GHz, but varying memory availability. P1 and P2 have 2GB, P3 has 4GB, and P4 has 8 GB. <br/>
3. All four processors have identical memory availability, 8GB, but varying speeds. P1 and P2 are 2GHz, P3 is 3GHz, and P4 is 4GHz. <br/>
4. All four processors are identical with a speed of 3GHz and a memory capacity of 8GB. Our system must handle the processes arriving sequentially, we cannot inspect the entire set of processes, as a whole, we have to schedule them in the order that they arrive. <br/>



