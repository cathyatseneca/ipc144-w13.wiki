Question 2 (20 marks): Programming

This question is in two parts read each part carefully.  Even if you do not know how to do one part properly you could still get full marks on the other parts.

All question relates to the problem of storing passenger information of trains.  Each train is represented by an integer array.  Each element of the array represents the number of passengers in a car of the train.  You will write the following functions:

Part A(10 marks):

void GetStats(int train[],int numcars ,int* most,int* least);

Each car of the train is numbered starting with the first car as 1.  numcars represent the number of cars in the train.  Find the cars with the most people and least people in them and pass their car number back through the pointers most and least.

Example (remember, this is just an example to help you understand the problem, do not use the specific values in your solution):  Suppose numcars was 5 and the train array looked like the following:

2
5	6	4	1
0	1	2	3	4

		car # 1 has 2 people in it.

Car number #3 (array at index 2) has the most people at 6.  Car number 5 (array at index 4) has the least people in  it at 1. Thus, function will pass back 3 for through the pointer most and 5 through the pointer least.  
 
Part B(10 marks):

int Load(int train[], int capacity, int numcars, int numpeople);

•	train is the array that represents the number of passengers in the train
•	capacity is the maximum number of people per car.
•	numcars is the number of cars
•	numpeople is the number of people you wish to load onto the train

Attempt to load the people into the train starting at the front of the train.  Each car can have no more than capacity people in it.  Return the number of people that could not be loaded (not enough room in the train).

Example (remember, this is just an example to help you understand the problem, do not use the specific values in your solution)  Suppose the train has 5 cars and each car can hold 10 people and you wanted to add 15 people.  (numcars = 5 and capacity = 10, numpeople=15)  Suppose that initially the train array had the following:

2	5	6	4	1
0	1	2	3	4

The number of people you want to add is 15.

When the function is done, the train array would be as follows:

10	10	8	4	1
0	1	2	3	4
The function would return 0 because 15 passengers could be fully loaded onto the train

 
