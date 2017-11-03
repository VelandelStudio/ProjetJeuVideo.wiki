# Review in Progress

## Content
1. [General](https://github.com/VelandelStudio/ProjetJeuVideo/wiki/Kanboard-:-Link%2C-Promote-and-Comment-your-tasks/#1-general)
2. [Link Tasks](https://github.com/VelandelStudio/ProjetJeuVideo/wiki/Kanboard-:-Link%2C-Promote-and-Comment-your-tasks/#2-link-tasks)
3. [Promote Tasks](https://github.com/VelandelStudio/ProjetJeuVideo/wiki/Kanboard-:-Link%2C-Promote-and-Comment-your-tasks/#3-promote-tasks)
4. [Comment Tasks](https://github.com/VelandelStudio/ProjetJeuVideo/wiki/Kanboard-:-Link%2C-Promote-and-Comment-your-tasks/#4-comment-tasks)
5. [Return to Kanboard page](https://github.com/VelandelStudio/ProjetJeuVideo/wiki/Kanboard)

## 1. General
This section contains advanced elements of the Kanboard. These elements are very specific and we do not use them every time. However, they are very useful to understand the different goals of a task or give critical informations to the people who are working on it.

## 2. Link Tasks
Tasks can be linked to each other. In other terms, you can say that some tasks can not be realised yet because they depend on other tasks that have also not been realised yet. It is some time important to specify which tasks is linked to which one in order to prevent someone that could start the task without having all elements to finish it properly. 

Most of the time, links take the form of "active - passive". 
Let's take an example: 
> Task A is Blocking Task B (Active Blocking link)<br>
> Task B is Blocked by A (Passive Blocking link)

**Please note that, in this section, all descriptions will be provided from the Active point of view.**
There are several types of links:
* _**Blocks / Is blocked by**_:<br>
This link is usually used to tell that a task is blocking another one. The linked task can not be started while the other one has not been finished yet.
* _**Duplicates / Is duplicated by**_:<br>
 This links is used to tell that a task is a copy from another one. We usually us this link on recursive tasks such as tasks associated to Weekly Meetings or Specification redaction.
* _**Is a parent of / Is a child of**_:<br> 
This link is similar to the _**Blocks / Is blocked by**_. The only difference is that the Parent task is not blocked by the development of Children and can be started at any time.
* _**Fixes / Is fixed by**_:<br> 
This link is used for Bug fixes so far. As you could read before, we can not go back on the board so if a task is finished and if we need to fix some elements in it, we just create a new task with this link between both.
* _**Relates to**_:<br> 
This is the only link that has no "active - passive" form. We use this one to tell that two tasks are related to each other but we do not have a link among the other one that describes that kind of link.

There is also a last link which is _**targets milestone/is a milestone of**_, but we are going to talk about this one in the next section.


To link a task to another one, just click on the arrow next to the TaskID and select the _**Add internal link**_ button.
![Add Internal Link](https://github.com/VelandelStudio/EnvironementPJV/blob/master/WikiImages/AddInternalLink.png?raw=true)


## 3. Promote Tasks
Promoting a task is once of the most advanced element of the Kanboard. It is something that we are doing with special tasks. When a task is promoted it means that it is a very important goal for the project and everybody should work on it. 
Promoting a task a something we are usually doing during a weekly-meeting. 

To promote a Task, you have to use the specific internal link _**targets milestone/is a milestone of**_. The "milestone" task will be marked with a green flag that shows it is an important step for the project. These type of tasks obey to special rules:

* A milestone task is related to many other tasks.
* Every tasks linked to the milestone must be achieved before the milestone one.
* The milestone task corresponds to the tasks that will link all other features (Refactoring task).

## 4. Comment Tasks
This last section is probably the easiest one but also very important. Kanboard has an integrated system of comments on every tasks. You can leave comments on a task to send a message or to tell/add something importzant to your teamates. It is one of the basic good practice in KanBoard utilisation. 

If you want to leave a comment on a task, just click on the arrow next to the TaskID and select the _**Add a comment**_ button.

![AddComments](https://raw.githubusercontent.com/VelandelStudio/EnvironementPJV/master/WikiImages/AddComments.png)

Please note that comments can be read if you click on the Task. Also, every time that you comment a task, a mail will be send to the team. This is usefull to know what is happening but use it with caution and try to not spamm your mates.

***

[Return to Kanboard page](https://github.com/VelandelStudio/ProjetJeuVideo/wiki/Kanboard)