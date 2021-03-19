
### Person
Any module owner is registered as a *person*. A person is not automatically a *user*:
- **First Name**
- **Middle Name** is optional.
- **Last Name**
- **Email Addresses** is optional but required for sending *invitations* . There may be more than one email, each separated by a semicolon. The first (or only) email is used when sending an invitation.
- **City Name**
- **Country of Residence** selected from a list of supported countries.
- **FREMO Owner Signature** used as prefix for module identity. Optional. If given, this person is regarded as FREMO-member. 

Personal data can only be added or edited by an administrator (global, country or group).

> GDPR note: Note that a *person* can be registered with minimum his *name*, *city* and *country of residence* by administrators in order to maintain module data for that person. So in some way this registration must be part of an agreement when a person want to participate in a module meeting where the persons modules are used. However, a *person* that becomes a *user* can accept the terms of use himself.

### User
A *person* can be invited to become a *user*. Only administrators can send invitations, which are emails send to the persons email addresses.
When the invited person respond to the invitation, he can sign up by creating a password. 
- **Email Address** is the username. 
- **Object Id** is a required value to provide when signing up. It will also be reset when changing password.
- **Last Login Time** of the user.
- **Last Accepted Terms of Use** is the time the user accepted the apps terms of use.
- **Last Password Reset Time** is the last time the user registered a new password.
- **Is Blocked** is set to YES if the user should be blocked for some reason.
- **Hashed Password** with a one-way encryption.
- **Is Country Administrator** let the user have access to all administrator functions within his country of residence.
- **Is Global Administrator** lets the use have access to all administrator functions for any country.

### Group
A group is any set of people that has a reason to administer modules collectively. The group may own modules and some group members are assigned to administrer both the group modules and the modules owned by group members.
- **Category** of group: *non-profit association* or *community*. The first has an official registration but the latter has not.
- **Full Name** is the official full name for the group.
- **Short Name** is max 10 characters, for example the abbreviation of the full name.
- **City or Region Name** of where the group has its residence or most of its members.
- **Country of Residence** selected from a list of supported countries. Note that a group can only have members from the same country.

#### Group Member
Any *person* can be added as a *group member*. Only administrators can add persons to groups. When a *person* is added to a group, the *data administrator*s in the group can manage that person's modules and stations.
- **Is Group Administrator** YES/NO default NO. Gives the user right to add an remove members.
- **Is Data Administrator** YES/NO default NO. Gives the user right to administer data about all member's modules.