## Authentication
`@POST("users/login")
    Single<Response<LoginResponse>> login(@Body LoginRequest loginRequest);`
* used for logging a user. As body request are the user email and entered password. As a result is returned the user email, generated token, and the list of roles attached to this user.

## Visualizing voting history 
`@GET("admin/voting-data-history/{email}")
    Single<Response<List<VotingDataResponse>>> getVotingData(@Path("email") String email);`
* used for retrieving voting history data. The path variable represents the mobile user email.

`@GET("admins/user-details/{email}")
    Single<Response<UserDetailsResponse>> getUserDetails(@Path("email") String email);`
* used for retrieving admin account details. The path variable represents the authenticated admin email.
