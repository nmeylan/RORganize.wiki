## When does notifications are created?
As you may notified, when you perform an action in RORganize, it create a notification.

For example, when you create an issue, update a document, these actions produce notifications.

Notifications are created after performing one of these 2 actions : 
* Creation
* Update

## How to produce notifications for a new model?
So you have created a new model and want it to produce notifications when you perform action on it?

All you have to do is to include this following code at the top of your model :

    include Rorganize::Models::Notifiable
    include Rorganize::Models::Watchable

## Workflow
Here a little schema that describe what is happening :
![](https://cloud.githubusercontent.com/assets/1909074/5803721/c8c95668-a000-11e4-9be9-16e7e0496878.jpg)