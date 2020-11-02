For this project we had to create 4 processors that will schedule 40 processes in different scenarios, using different algorithms. We began organizing our code by creating a main.cpp that will run and the user can provide input of which algorithm and scenario they want to run along with providing a seed value to generate the random 40 processes. 

The information about the 40 processes are held in multiple queue data structures. One of the queues keeps tracks of the process number 1 to 40 just to make sure the correct amount of processes are all scheduled and completed. The next queue holds the randomly generated service time, and the third holds the randomly generated memory requirements. 

We have two files, once called SJF and one FIFO, where the arguments passed include the memory requirements and speed requirements based on the scenario chosen. In addition, they also receive the three queues holding the processes information generated from the main. 

In order for our simulator to work, we decided to create a struct called processors, where we can create 4 processor objects that all contain processor information such as the current process ID, the current processes's services time, the current processes's memory capacity, and the remaining time of the current process. This information helps keep track of which processors are full, which are running, and what process each processor contains.

When running the different algorithms correctly, the processes must be stuffed into the processors in the correct order. For example, when completing FIFO, we must make sure that the front of the queue is the next process to be scheduled. For SJF, we must make sure that the next process to be scheduled is the one with the smallest service time. Keeping this in mind, we also need to have another check that the process being scheduled fits into the processor by looking at the memory requirements of each.

The following diagram provides an overview on the organization:

![Image of Compiler](https://github.com/karlydisanto/OS_Project1/blob/main/project1_os.png)




