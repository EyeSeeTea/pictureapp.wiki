 [Kinds of questions and relations](Navigation-engine#kinds-of-questions-and-relations)

 [ Kinds of tabs ](Navigation-engine#kinds-of-tabs)

 [Navigation engine](Navigation-engine#navigation-engine)


***

###   [Kinds of questions and relations](Navigation-engine#kinds-of-questions-and-relations)

Before start to modify the csv files:
- In reference to the IDE: Currently the "instant run" does not update the Assets folder so the changes in the csv will not be reflected when reinstalling the application.

Since it takes a long time in clean and build it may be better to disable it for tasks in which csv are modified.

- In reference to the application: It is necessary to delete the database and restart the application to update the database from the csv.

We have several types of special questions that are identified by the operation of your QuestionRelation, are: Reminders, warnings, counters.

In addition there are two types of parent-child relationship with the same type of operation (1). They are the parent child relationships within the same header within a multiquestion tab, that is invisible to the navigation enigne, and parent-child relationships between questions that the navigation enigne uses.

The Parent-child relationships are explained in [database section](https://github.com/EyeSeeTea/pictureapp/wiki/Database#parent-child-operation)

Do not confuse with the "id_parent" field of the questions that are not being used.

And remember, the options for a question are related from the answer table. The QuestionOptions table is only used for the question relations.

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


### Warning

The warning option is a bit different. The warning relation is created in the QuestionThresholds table, and create a limit between the minValue and the maxValue for a QuestionThresholds id_question.
The id_question in question_relation is the Warning question.

QuestionThresholds table:

|id_question_relation |id_question |id_match |minValue |maxValue |
|:-:|:-:|:-:|:-:|:-:|
|1|4|1|10|20|


Match table:

|id_match |id_question_relation |
|:-:|:-:|
|1|1|

QuestionRelation table:

|id_question_relation |operation  |id_question|
|:-:|:-:|:-:|
|1|8|3|
 
This is a example from real laos csv

The question id 4 is age question, if you enter a value between 10 and 20, it will show the question warning id 8 that we found in the QuestionRelation.
 
### Specials Question Output:

We mainly have two types of question output. 
Questions with options, and questions without options.
The new especial output (at this moment not merged)
IMAGE_3_NO_DATAELEMENT: this question is an image_3 but without dataElement. 
And we use it together with HIDDEN questions.

The Hidden questions are not displayed. But its value is saved. The value is switched depending on the match or not match (depending on the no_datament). More info of match relation in the Q6 example inside of the [ Myanmar initial diagram ](Navigation-engine#myanmar-initial-diagram) and in [database section](https://github.com/EyeSeeTea/pictureapp/wiki/Database#match-operation)
 
QUESTION_LABEL Only displays the image and text.

***

###   [ Myanmar initial diagram ](Navigation-engine#myanmar-initial-diagram)

![myanmar initial diagram](https://cloud.githubusercontent.com/assets/5302538/20109711/956cb42a-a5e1-11e6-854a-5d28684f87e0.png)

[or download html and image as zip](https://github.com/EyeSeeTea/pictureapp/files/578895/Myanmar_example.zip)


***

###   [ Kinds of tabs ](Navigation-engine#kinds-of-tabs)

Currently the questions are grouped by tab and each tab represents a page or screen.

In the database the questions are grouped by headers, which are grouped by tabs.

Currently we use two types of tab, TAB_DYNAMIC_AUTOMATIC_TAB that is used to represent a single question, and TAB_MULTI_QUESTION that will represent all the questions within the same tab.

A page with many questions will contain many questions with the same header and same tab, being the tab of the type TAB_MULTI_QUESTION. Its parent layout have scroll.

The pages with only One question occupying the entire screen should be a TAB_DYNAMIC_AUTOMATIC_TAB.  Its parent layout haven't scroll.

***

###   [Navigation engine](Navigation-engine#navigation-engine)

### What is the navigation engine?

Is a engine used to navigates a graph constructed by question nodes.

The engine constructs a graph starting from questions and builds all the connections between the questions.
It which links the questions to each other according to or according to their order (which determines their siblings) and their parent-child relationships.

Its function is to allow us to navigate from an node to the next or the previous node.

The engine annotate all the especial questions and controls when shown or hidden this nodes.

### How works


|Class |Description |
|:-:|:-:|
|DynamicTabAdapter|The DynamicTabAdapter controls the navigation engine using the navigationController.|
|NavigationController|Controller in charge of moving next, previous according to the answers and state of questions. |
|QuestionCounter|POJO that represents a counter question, is never shown but its value is increased with every repetition of a given question + option.|
|QuestionNode|POJO that represents a node in the graph that tells where to go next or back|
|StatusChecker|Base class that helps a QuestionNode to decide whether isEnabled (visitable) or can be seen during a previous/review action.|
|ReminderStatusChecker|Checker that helps to decide if a node is visible or not according to the current survey values. This policy will be attached to those nodes with a Reminder relationship.|
|WarningStatusChecker|Checker that helps to decide if a node is visible or not according to the current survey values. This policy will be attached to those nodes with a Reminder relationship.|

### Navigation Engine order

The graph path starts from a questionRoot, the first level is a group of questions without parent ordered by order field. The questionRoot is the lowest question.


The following questionNode for a questionNode is chosen in this order:

First, the children. If the questionNode have children (if the combination of question+option exists with "parent-child" operation, its have children), the next question node is, the questionNode child with the lowest order.

The exception of this is in the questionRoot questionNode because the questionRoot  haven't parents.

Second, the sibling, if the questionNode have more QuestionNodes in the same level (same parent, or without parent in the first level), the sibling is the questionNode  with the lowest order starting from the actual questionNode order). 

When the questionNode don't have more siblings or children, the selected path into the graph is finished.


### Navigation Engine workflow

![](https://cloud.githubusercontent.com/assets/5302538/20085444/33ea935c-a569-11e6-8770-87386bd61376.png)

When a survey fragment starts, the DynamicTabAdapter creates the NavigationController using the NavigationBuilder buildController method.
   
- NavigationBuilder

The NavigationBuilder is in charge of constructing the graph, starting from a questionRoot that is the lowest order question without parents.

Starting from the questionRoot creates all the QuestionNodes executing buildNode() method,

That method:
Annotates all the warnings in a map.
Subscribes all the question nodes who have warnings
Builds the children recursively.
Builds the siblings recursively
Builds the counters


- QuestionNode

The QuestionNode constructor builds the status checker and save the StatusChecker for a normal questions, the WarningStatusChecker for the warning questions, and the ReminderStatusChecker for the reminders. 

The QuestionNode have some private variables: question(the node question), warnings(list of associated warnings), counters(list of associated warnings), StatusChecker, navigation list (children questions, next).

Question node have parentNode, sibling, and previousSibling too.


Relevant methods:
previous()
returns find the previousSibling enabled recursively, or the parent if don't have previous sibling or the previous siblings are not enabled.

next(Option)
returns the next questionNode active, searching first by question+option(child) and later the nextBySibling
next()
returns the next sibling, if is not enabled move to the next(null) recursively.

- NavigationController

After the navigationController was created by the NavigationBuilder, is the DynamicTabAdapter the in charged of  the navigationController.
The navigationController looks into the questionNodes for find the next QuestionNode or the previous questionNode, or for knows the type of QuestioNode (warning, reminder, counter...) or other information like the StatusChecker.

NavigationController methods (Controlled by DynamicTabAdapter) :
The NavigationController have isMovingToForward, rootNode, visited list, nonVisibleNode currentTotal and currentPosition variables.

currentTotal is the total of the question total field in the database. Is used for pagination, and it could be change when the user moves between the nodes.

currentPosition is actual position of the navigation.

isMovingToForward  its a flag used to prevent a multiple click of the user in the same option (this could skip some questions)

nonVisibleNode A reference to a node that is shown it wont be shown up in previous movement such as Warnings

rootNode Points to the first question. Its used to move to the init.


Question previous()
find the previous question from the QuestionNodes.

QuestionNode findNext(Option)
find the next QuestionNodes from given option(or null) and returns a children questionNode if exists, or a sibling 
node if exists.

- QuestionCounter

The question Counter is used to increase the counter, show the number, or finish the counter if the limit was exceeded.

- StatusChecker

It's used to know if the questionNode is enabled (to show or ignore that questionNode), and if is visible in review mode.

- ReminderStatusChecker

Its extends StatusChecer, and overwrite some methods like isEnabled() to know if the Reminder is enabled.

- WarningStatusChecker

Its extends StatusChecer, and overwrite some methods like isEnabled() to know if the warning is enabled.


The follow JavaDoc contains more information

### Navigation Engine Javadoc

 [Navigation Engine Javadoc](https://github.com/EyeSeeTea/pictureapp/files/577223/navigationbuilder.zip)

### Navigation Engine Uml 

![](https://cloud.githubusercontent.com/assets/5302538/20085437/2c6e62a2-a569-11e6-9842-703d68cf0600.png)

***
