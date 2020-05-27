### Authentication

Authentication is provided through Forms using Angular features.
The data which are expected from the user are: email and password. These 2 fields are validated by some Angular required validations.

If the user has Admin role, there will be the second authentication step, by one time password sent via email. (_This should be implemented_).
The user authentication token is saved in session storage and it is cleared when user leaves the app page.

If user credentials are wrong, a message will appear, saying about it. 

Further, depending on user role, will be loaded user specific component. 