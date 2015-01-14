## What happen when version start date or/and due date change

You should know that issues can have a start date and a due date.

The start date should be strictly inferior than the due date.

In addition, issues can belong to a version. A version has a start date and a due date too.

When an issue is put into a version, version's dates are the limits and issue's dates should be contained between these limits. 

Here a simple schema :

![](https://cloud.githubusercontent.com/assets/1909074/5743812/0234100c-9c1c-11e4-9e33-aa840084cd09.png)
**Here an issue that belong to a version, which dates between version limits.**

***

![](https://cloud.githubusercontent.com/assets/1909074/5743813/0235738e-9c1c-11e4-9ca8-e5cbbfd403c9.png)
**Version start date has changed, so issue start date has to change too. _Issue's duration as been changed from 3 to 2 days_**

***

![](https://cloud.githubusercontent.com/assets/1909074/5743811/022c761c-9c1c-11e4-9cb9-f52497334840.png)
**Version target date has changed, so issue due date has to change too. _Issue's duration as been changed from 3 to 2 days_**

***

![](https://cloud.githubusercontent.com/assets/1909074/5743810/022a437e-9c1c-11e4-9ccd-cf4fc9acea90.png)
**Version start date has changed, but the new issue start date is greater than its proper due date, so it's due date is dropped.**

***

As you may notified, issue's duration has been changed during the modification. You should be careful when you want to update version's start date or due date.

If you want to manage your task organizations, you should use the ["Gantt" chart feature](https://github.com/nmeylan/RORganize/wiki/User-guide---Plan-your-versions), in edition mode. 