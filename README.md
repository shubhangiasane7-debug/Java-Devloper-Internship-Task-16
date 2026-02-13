# Java-Devloper-Internship-Task-16
Java Internship Task 16 Solution
– Executor Framework (Task Scheduler)
📖 Project Description
This project demonstrates the use of Java Executor Framework to manage and schedule multiple tasks using a Fixed Thread Pool.
Instead of creating threads manually, the ExecutorService is used to efficiently handle task execution and improve performance.
🎯 Objectives
Replace manual thread creation with ExecutorService
Create Fixed Thread Pool
Submit multiple tasks
Monitor task execution
Gracefully shut down executor
Compare performance with traditional threads
🛠 Tools & Technologies
Java
ExecutorService
ThreadPoolExecutor
Fixed Thread Pool
🚀 Features
Creates a fixed thread pool of 3 threads
Submits 5 tasks for execution
Executes tasks in parallel
Measures total execution time
Gracefully shuts down executor
💻 How To Run
Open Eclipse / VS Code / Command Prompt
Compile the program:
Copy code

javac TaskSchedulerApp.java
Run the program:
Copy code

java TaskSchedulerApp
🖥 Sample Output
Copy code

=== Executor Framework Task Scheduler ===
Task 1 started by pool-1-thread-1
Task 2 started by pool-1-thread-2
Task 3 started by pool-1-thread-3
Task 1 completed
Task 4 started by pool-1-thread-1
Task 2 completed
Task 5 started by pool-1-thread-2
Task 3 completed
Task 4 completed
Task 5 completed
All tasks finished!
Total Execution Time: 4000 ms
📊 Performance Comparison
Traditional Threads
Executor Framework
Manual thread creation
Automatic thread management
High memory usage
Optimized resource usage
Difficult to manage
Easy to scale
Less efficient
More efficient
