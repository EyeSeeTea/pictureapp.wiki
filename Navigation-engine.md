 [Kinds of questions and relations](Navigation-engine#kinds-of-questions-and-relations)

 [ Kinds of tabs ](Navigation-engine#kinds-of-tabs)

 [Navigation engine](Navigation-engine#navigation-engine)


***

###   [Kinds of questions and relations](Navigation-engine#kinds-of-questions-and-relations)

Before start to modify the csv files:
- In reference to the IDE: Currently the "instant run" does not update the Assets folder so the changes in the csv will not be reflected when reinstalling the application.

Since it takes a long time in clean and build it may be better to disable it for tasks in which csv are modified.

- In reference to the application: It is necessary to delete the database and restart the application to update the database from the csv.

We have several types of special questions that are identified by the operation of your questionRelation, are: Reminders, warnings, counters.

In addition there are two types of parent-child relationship with the same type of operation (1). They are the parent child relationships within the same header within a multiquestion tab, that is invisible to the navigation enigne, and parent-child relationships between questions that the navigation enigne uses.

The Parent-child relationships are explained in [database section](https://github.com/EyeSeeTea/pictureapp/wiki/Database#parent-child-operation)

Do not confuse with the "id_parent" field of the questions that are not being used.

New kinds of questions:

|Name|Description   |
|:-:|:-:|
|Reminders|Reminder relationships are reminders to the user, they do not save any value and you can advance to the next question.|
|Warnings| Warning type relationships alert the user from a wrong option and prevent the user from moving forward, and minValue and maxValue are limited in the QuestionThresholds table.|
|Counters| The counter type relationships are questions that count the number of times the user selects them, exits the possibility of going back without counting the pulsation and can only be advanced if the limit is exceeded. They are limited by the factor field, if this is 0 the limit is infinite.|


***

###   [ Kinds of tabs ](Navigation-engine#kinds-of-tabs)


***

###   [Navigation engine](Navigation-engine#navigation-engine)


***
