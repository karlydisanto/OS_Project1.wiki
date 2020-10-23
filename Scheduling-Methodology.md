# Scheduling Methodologies
### Goal: <br/>
Our goal for choosing these algorithms is to minimize total turnaround time. In other words, we want to minimize the total amount of time it takes for all the processes to complete.

## First In First Out (FIFO)
The FIFO method allows for the first processes that enter the ready queue to be scheduled and executed first. This method can be compared to having a line in a coffee shop. The first people in the shop are the first to be served. Similarly the processes that come into the ready queue first, will be the first to have allocation on the CPU. <br/>

A benefit of using the FIFO method is that it is universally accepted and trusted. It is also easy to implement and understand. A disadvantage of using FIFO is that it might not always generate the best turnaround time. This is due to the fact that it is non-preemptive. This means that whatever job is on the CPU must finish before another process can enter. This can cause an issue because certain processes can take longer than others, however if it arrived first in the ready queue it will always be processed first no matter the size. <br/>

We ultimately chose this method first because it is the most simple scheduling algorithm. Therefore, it will serve as a good base method as we demonstrate a more complex algorithm. 


## Shortest Job First (SJF)
The SJF method calls for the shortest process in the ready queue to be executed first. If there is only a single job in the queue, then that one will be allocated on the CPU until a shorter process enters. As more processes enter, the shortest one will always be executed first. <br/>

Unlike the FIFO method, a benefit of the SJF algorithm is that it will always aim to produce the shortest turnaround time. This means that the shortest process will always be favored. <br/>

However a drawback of using the SJF algorithm is starvation can occur. Starvation is when a process is continuously denied the resources to complete its job. This can happen in the SJF method because as more processes enter the ready queue, if they are shorter than the process already on the CPU priority will be given to that new process. Therefore, not all process will ever be complete. 

However, we chose to complete this algorithm because it is ultimately the most optimal. In other words, the average turnaround time and the average wait time are the shortest. 