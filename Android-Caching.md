For caching was used the **Room** database provider. At the moment, it is used for caching the user details, especially for the admin user.

The data which is included in the local database are requested from the server-side when the user is logged for the first time into the mobile application.
Otherwise, the local database is just updated, so that if on the server where done some changes into the user account, when that user will login into the mobile app, the database will be up to date.
