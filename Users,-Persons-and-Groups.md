
### Person
Any module owner is registered as a *person*. A person is not automatically a *user*:
- **First Name**
- **Middle Name** is optional.
- **Last Name**
- **Email Addresses** is optional but required for sending *invitations* . This is a semicolon separated list.
- **City Name**
- **Country of Residence** selected from a list of supported countries.
- **User** is set if the *person* is a user.

### User
A *person* can be invited to be a user. Only administrators can send invitations, which are emails send to the persons email addresses.
When the invited person respond to the invitation, he can sign up by creating a password. 
- **Email Address** is the username. 
- **Object Id** is a required value to provide when signing up. It will also be reset when changing password.
- **Last Login Time** of the user.
- **Last Accepted Terms of Use** is the time the user accepted the apps terms of use.
- **Last Password Reset Time** is the last time the user registered a new password.
- **Is Blocked** is set to YES if the user should be blocked for some reason.
- **Hashed Password** with a one-way encryption.

### Group
A group is any set of people that has a reason to administer modules collectively. The group may own modules and some group members are assigned to administrer both the group modules and the modules owned by group members.
- **Category** of group: *non-profit association* or *community*. The first has an official registration but the latter has not.
- **Full Name** is the official full name for the group.
- **Short Name** is max 10 characters, for example the abbreviation of the full name.
- **City Name** of where the group has its residence or most of its members.
- **Country of Residence** selected from a list of supported countries. Note that a group can only have members from the same country.

#### Group Member
- **Is Global Administrator** YES/NO default NO. Gives the user access to all functionality across all countries.
- **Is Country Administrator** YES/NO default NO. Gives the user access to all functionality for his country of residence.