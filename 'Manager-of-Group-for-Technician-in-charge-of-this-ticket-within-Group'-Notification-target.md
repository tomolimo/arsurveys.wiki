## 'Manager of Group for Technician in charge of this ticket within Group' Notification Target

One use case of this plugin is to alert managers of teams when a negative satisfaction survey has been answered to by a requester, in order to find the root cause for this, and to improve the overall team performance and overall customer satisfaction.

### Configuration
To do this, with this plugin it is very simple:

* define a group in GLPi in which you set all the technicians you want to monitor. 

[[images/arsurveys - group definition.png]]

I set red boxes around the mandatory fields.

* add users you want to monitor
* add one (or several) manager(s) to this group (mandatory if you want them to be notified)
* Add this group to 'Negative Survey Results' notification in the targets:

[[images/arsurveys - negative notification with group.png]]

### Behavior
With this configuration, when a ticket is solved and the requester answers with a negative satisfaction to the survey, if a 'technician in charge of this ticket' belongs to the group then the manager of the group will receive a notification.
This mechanism doesn't need the group to be assigned to the ticket, but only to have at least one of the technicians assigned to the ticket belonging to the group.

### Positive Survey Results
Of course these explanations are similar for Positive Survey Result Notifications :smiley: 