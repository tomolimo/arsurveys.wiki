## General Configuration

### Go to 'Setup > General' and then tab 'AR Surveys'.

Here are the default values for the Negative Threshold and for the Positive Threshold.
These values are respectively used as default values for the Notifications Type: 'Ticket Surveys' and Events 'Negative Survey Result' or 'Positive Survey Result'.

These values are used like following with the satisfaction survey result:

* if satisfaction survey result <= Negative Threshold then a corresponding 'Negative Survey Result' notification is sent.
* if satisfaction survey result >= Positive Threshold then a corresponding 'Positive Survey Result' notification is sent.

Also here is the default value for the sending or not of the 'Positive Notifications' in case requester's comment to survey is empty.

By default the positive notifications are sent whether requester's comment to survey is empty or not, but it can be disabled so that notifications will not be sent when comment is empty.

This can be useful to minimize notifications, to be alerted only when requester has something special to say.

[[images/arsurveys - general setup.png]]

For example: on above screen copy if 'Satisfaction Survey Result' is less than or equal to 2 then a Notification will be sent to notification targets (see [[Use]]).