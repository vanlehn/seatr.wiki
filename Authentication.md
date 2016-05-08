#Logic for the Auth Module:

###AuthenticationService.java : 
Before storing the password, we salt it with a fixed string and then encrypt it.
Every time we get the password from the server, before matching it we decrypt it.

For superadmin user, we manually enter a user, pass combination on the database with 
username: superadmin and to set the password you could run the main function in AuthenticationService to get the encrypted password. 
Only one user - with username superadmin can make superadmin requests.

###RestAuthenticationFilter.java : 
In this class, I’m getting the authorisation header and sending it to AuthenticationService.
I’m checking the “path” to check if its a CourseCreateRequest or a SuperAdminRequest.

If its a CourseCreateRequest or SuperAdminRequest, then I need not check if the User has access to that course from the UserCourseMap table.

If its a SuperAdminRequest I also need to reject all users who are not with username “superadmin”

###MultiReadHttpServletRequest.java : 
It is just a wrapper over HttpServletRequest in which you can read the RequestBody multiple times.

superadmin can create courses.
users can create courses for which they will have access/

