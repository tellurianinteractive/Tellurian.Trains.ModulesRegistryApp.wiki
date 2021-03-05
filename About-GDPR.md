### What is GDPR?
The *General Data Protection Regulation* (GDPR) is a regulation in EU law on data protection and privacy in the European Union (EU) and the European Economic Area (EEA). The GDPR's primary aim is to give individuals control over their personal data and to simplify the regulatory environment for international business by unifying the regulation within the EU. Read more about [GDPR on Wikipedia](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation).

### Scope
The descriptions in this document concerns *The Module Registry* web application, hereinafter referred to as *the application*.

### Handling personal data
In *the application* personal data is not available publicly.
- Only *logged in users* have access to data according to the rights given.
- Some users are promoted to *administrators*, and there are three levels of rights: *global*, *country* and *group*.
- Only *administrators* have access to enter and modify personal data in the context they have rights.
- Only *administrators*, *meeting organizer* and *module owners* can see any personal data and the modules owned by a person, and only in the context or their role.

This means that the visibility of personal data, including owned modules are very restricted, without compromising flexibility. 
- Any *user* can maintain their own modules.
- A *group administrator* can add/remove members in the group and maintain all modules owned by persons that are member of the group.
- A *country administrator* can maintain groups in the country and maintain all modules owned by persons and groups that resides in that country.
- A *global administrator* can maintain groups in all countries and all modules.
- A *meeting organizer* can maintain all submitted modules, which is needed to make corrections.

### User Consent
A *user* that log into the application must agree to the *terms of use*. This is the personal consent for a *user*.

A *user* with *administrator rights* may register other *persons* as owner of *modules*. 
In order to do so, the *user* must have that person's consent, and is also responsible for getting that consent.
The *user* can get this consent in several ways:
- By personal consent from the person in question.
- By specifying conditions for membership in a club or community.
- By specifying conditions for participating in a module meeting.

### Storing Data
Data in *the application* is stored in an *Azure SQL Database* in *Microsoft Azure* on servers located within Europe.

The following properties are stored about *module owners*: *full name*, *city of residence*, *country of residence* and optionally *email* and *FREMO owner signature*.

The following properties are stored about *users*, i.e. persons that can login to the application: *email*, *hashed password*, *last login time*, *last time terms of use was accepted*, *last time the email vas confirmed*. 

### Sharing Data
*The application* does not share data or tracking of users with any third party, and perform no logging of personal data.

### Transparency
All application code for *the application* is *open source*. 
The frameworks that the code is built on are used are also *open source*; *.NET*, *ASP.NET*, *Blazor* and *Entity Framework*.
*The application* uses the following proprietary services: *Microsoft Azure App Services*, *Microsoft Azure Sql Server*, and *Twilio SendGrid*.