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

### New kinds of questions:

|Name|Description   |
|:-:|:-:|
|Reminders|Reminder relationships are reminders to the user, they do not save any value and you can advance to the next question.|
|Warnings| Warning type relationships alert the user from a wrong option and prevent the user from moving forward, and minValue and maxValue are limited in the QuestionThresholds table.|
|Counters| The counter type relationships are questions that count the number of times the user selects them, exits the possibility of going back without counting the pulsation and can only be advanced if the limit is exceeded. They are limited by the factor field, if this is 0 the limit is infinite.|

## How create these relations

### Counter:
They are built with the following relationships:

QuestionOption table:

|Id_question |id_option |id_match |
|:-:|:-:|:-:|
|1|1|1| 

Match table:

|id_match |id_question_relation |
|:-:|:-:|
|1|1|

QuestionRelation table:

|id_question_relation |operation  |id_question|
|:-:|:-:|:-:|
|1|1|2|

Question 1 with option 1 activates option 2 of type counter.

We have an example of this in the question Invalid, and it is explained with the commented diagram of the initial csv of myanmar. [ Myanmar initial diagram ](Navigation-engine#myanmar-initial-diagram)

### Reminder

We have an example of this in laos.

In the Question(id 2, reason) with each of its option activates the Question (id 14 reminderNotTested) or in case of choosing the option pv + pf or pv in the Question (id 5, result ) it activates (id 12 ReminderHospital).

They are built with the following relationships:

QuestionOption table:

|Id_question |id_option |id_match |
|:-:|:-:|:-:|
|1|1|1| 

Match table:

|id_match |id_question_relation |
|:-:|:-:|
|1|1|

QuestionRelation table:

|id_question_relation |operation  |id_question|
|:-:|:-:|:-:|
|1|4|2|
 
The id question 1 and option 1 activates the question id 2 type (4, type reminder).
Note: The reminder should be the next question in the navigation flow, for example could be a child of Q1 and O1, or a question with higher order position.



***

###   [ Myanmar initial diagram ](Navigation-engine#myanmar-initial-diagram)

![myanmar initial diagram](https://cloud.githubusercontent.com/assets/5302538/20085530/f128b19c-a569-11e6-8cf5-4bd1b33cbe77.png)

***

###   [ Kinds of tabs ](Navigation-engine#kinds-of-tabs)


***

###   [Navigation engine](Navigation-engine#navigation-engine)


***
