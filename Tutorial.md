Welcome to the LFJ-LFM wiki!


to use this model you need to create a Manager object:

`User = Manager()`
 

Now the manager can add Machine objects:

`User.addMachine()`

Also, the manager can add Task objects:
`User.addTask(time, [list of machines that can do this Tasks])`
time is the required time to process this task for the machine

for example: 
`User.addTask(5, [0,2])`
which means that this Task needs 5 units of time and it can be done on machines with the id numbers of 0 and 2.

You can print the existing Tasks and Machines by using these methods:

`User.printTasks()`
`User.printMachines()`

After defining Tasks and Machines now is the time to start assigning tasks to machines and set passing time.

you can do this by using this method. It can automatically assign tasks and start the processing procedure. if you give time more than required it will end the process in an earlier moment.

`User.passTime(time)`

for example:

`User.passTime(10)`
which gives 10 units of time to the machine for process.

In the end, you can get a report of the total needed time and which machine did what tasks. Total time is calculated by the Critical Path Method (CPM).

User.report()


Finally, it is necessary to mention that under equal conditions in the selection of tasks, a task is selected that has more processing time


There are other methods that can be used. You can see the code and learn them yourself:)
Have fun.


















