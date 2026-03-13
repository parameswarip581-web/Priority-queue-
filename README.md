# Priority-queue-
Practice program 
queue = []
def insert(item, priority):
 queue.append((priority, item))
    print "Inserted:", item
def delete():
    if len(queue) == 0:
        print "Queue is empty"
        return
    highest = 0
    for i in range(1, len(queue)):
        if queue[i][0] > queue[highest][0]:
            highest = i
    item = queue.pop(highest)
    print "Removed:", item[1]
def display():
    print "Queue elements:"
    for p, item in queue:
        print item, "Priority:", p
insert("Task1", 2)
insert("Task2", 5)
insert("Task3", 1)
display()
delete()
display()
OUTPUT:

Inserted: Task1
Inserted: Task2
Inserted: Task3
Queue elements:
Task1 Priority: 2
Task2 Priority: 5
Task3 Priority: 1
Removed: Task2
Queue elements:
Task1 Priority: 2
Task3 Priority: 1
