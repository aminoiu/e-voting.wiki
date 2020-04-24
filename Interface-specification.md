| **Endpoint identifier**  | **Method**  | **Method**  | **Message Details**  |
| ------------- | ------------- | ------------- | ------------- |
| @PostMapping(value = "/api/auth/signin")  | POST  | authenticateUser  | n/a  |
| @PostMapping(value = "/api/auth/signup")  | POST  | registerUser  | n/a  |
| @PostMapping(value = "/evoting/admins")  | POST  | createAdmin  | n/a  |
| @GetMapping(value = "/evoting/candidate/{email}"  | GET  | getByEmail  | n/a  |
| @PostMapping(value = "/evoting/candidate")  | POST  | createCandidate  | n/a  |
| @PutMapping(value = "/evoting/candidate")  | PUT  | updateEmail  | n/a  |
| @DeleteMapping(value = "/evoting/candidate")  | DELETE  | deleteCandidate  | n/a  |
| @PostMapping(value = "/evoting/voter/castVote")"  | POST  | saveVote  | n/a  |
| @GetMapping(value = "/evoting/voter/{email}"  | GET  | getByEmail  | n/a  |
| @PostMapping(value = "/evoting/voter")  | POST  | createVoter  | n/a  |
| @PostMapping(value = "/evoting/admin/createVotingSession")  | POST  | saveVoteData  | n/a  |