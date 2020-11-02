Throughout our attempt of creating this simulator, we have gathered lots of data. Using our knowledge from class and other outside knowledge the results we expected our simulator to have are as follows:

- The average turnaround time FIFO > The average turnaround time SFJ

- The average waiting time FIFO > The average waiting time SJF

- The ordering for FIFO is just simply taking the process at the front of the queue and scheduling it to the next processor in which it can fit, depending on the scenario

- For SJF, we had to create a priority queue in order to make sure that the processes were scheduled in the correct order. At the top of the priority queue would be the processes with the shorter service time

- We used the seed value of 5 and the following processes were generated with the service times and memory capacity

![Image of Seed Answers](https://github.com/karlydisanto/OS_Project1/blob/main/seedAnswers.png)

## Complications
Undergoing the creation of our simulator, we ran into various errors resulting in lack of data. 

Both of our algorithms compiled completely and were called from the main, where they were provided with the correct data in order to run, however, the outputs ceased to print to the terminal. In addition, we tried printing the outputs of our algorithms to a file, but that did not seem to solve our problem. 

As a result, we lack the specific times for both algorithms.

