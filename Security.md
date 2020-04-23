## Web Security

For securing the web system, was implemented an authorization and authentication system based on **JWT**(JSON Web Tokens).

**What does it mean and how it works?**

A token is a piece of data which only **Server X** could possibly have created, and which contains enough data to identify a particular user.

You might present your login information and ask **Server X** for a token, and then you might present your token and ask Server X to perform some _user-specific action_.

### User roles
**Administrator** - Can start a voting session; add/delete candidates and voters; generate reports.
**Voter** - Can vote for a session were was added; visualize history voting data were he/she was involved.
**Candidate** - Can create/edit his/her profile; visualize history voting data were he/she was involved
### Registration
Registration is done only for administrator user.
When the voting session is created, each voter and candidate is registered within the system.
### Authentication
Users with voter and candidate roles can authenticate within the system, just by submitting his/her e-mail and saved password.
### Password hashing
For users password security, is welcomed to save these in database, in encoded form. For this was implemented a custom encoder. The plain text of the password is hash-ed with a salt. A salt is added to the hashing process to force their uniqueness, increase their complexity without increasing user requirements, and to mitigate password attacks like rainbow tables.
Hash is generated using PBKDF2(Password-Based Key Derivation Function 2) algorithm.