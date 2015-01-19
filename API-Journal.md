## When does journals are created?
As you may notified, when you perform an action in RORganize, it create a journal.

For example, when you create an issue, update a document, delete a member, these actions are logged.

Journal are created after performing one of these 3 actions : 
* Creation
* Update
* Deletion

## How to log actions for a new model?
So you have created a new model and want it to create journal when you perform action on it?

All you have to do is to include this following code at the top of your model :

`include Rorganize::Models::Journalizable`

## Workflow
Here a little schema that describe what is happening :
![](https://cloud.githubusercontent.com/assets/1909074/5803722/c8cfd3b2-a000-11e4-8ed2-77d72df00a96.jpg)