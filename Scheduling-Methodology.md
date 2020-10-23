# Scheduling Methodologies
### Goal: <br/>
Our goal for choosing these algorithms is to minimize total turnaround time. In other words, we want to minimize the total amount of time it takes for all the processes to complete.

## First In First Out (FIFO)v
The FIFO method allows for the first processes that enter the ready queue to be scheduled and executed first. We chose this methodology first because it is the most simple scheduling algorithm. Therefore, it will serve as a good base method as we demonstrate a more complex algorithm. 


## Shortest Job First (SJF)
The SJF method calls for the shortest process in the ready queue to be executed first. If there is only a single job in the queue, then that one will be allocated on the CPU until a shorter process enters. As more processes enter, the shortest one will always be executed first. We chose to complete this algorithm because it is ultimately the most optimal. In other words, the average turnaround time and the average wait time are the shortest. 