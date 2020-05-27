### Admin module

The reason why this project should have an Admin module, is because only this type of user can start a new voting session and have some more administratively possibilities.

The project itself is separated is some sub-projects, which represents each type of user: Admin, Candidate, Voter.
Because we have to operate with sensitive data, we have to make everything possible to avoid some data intersection. So, using Angular routing, we can easy to navigate from Home page to each of these 3 Angular sub-projects.

**Admins should have next possibilities:**
1. Create a voting session and start it. This will trigger e-mails to voters and candidates.
2. Can manage created/started sessions.
3. Generate reports.
4. Manage statistics.
5. With voting session, will be generated accounts for each candidate and voter.