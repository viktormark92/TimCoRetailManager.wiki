#  Creating WebAPI with Authentication

## Update NuGet Packages
1. * Select All and unselect bootstrap 3.3.7
1. * Update these files and accept licens etc...

## Walk through the folders
* App_Start - RouteConfig: This is for MVC.
* App_Start - WebApiConfig: This is for WebAPI.
These are routing paths. If we have a domain name, then WebAPi routing. If not, then MVC routing.
* App_Start - IdentityConfig: Here is the UserValidator.

## [Authorize]
With this attribute, you are able to restrict your pages. E.g.: Only users are allowed to see this page.

### Admin account
It is common, but not really a good idea. Your username and password can be stored in the code, which is quite dangerous.

### Postman
It is a tool to making API development simple. Download.
1. Creating a new user. 
POST: http://localhost:28924/api/account/register
Check before: Help/Api/POST-api-Account-Register So you will know how to describe a new user. Then..:
 Postman -> Body -> raw -> JSON
{
	"Email": "vi*********2@gmail.com",
	"Password": "**********#",
	"ConfirmPassword": "**********#"
}
2. Send -> STATUS: 200 OK should be. It means: yes, everything worked.

3. Create a new tab in postman. Get a token.
Here we are able to decide the logged in period time.
* GET: http://localhost:28924/token ( this is a Git command (difference between Git and Postman)
* Body -> x-www-form-urlencoded
grant_type password
username vi*********2@gmail.com
password **********#

4. SEND
* access_token : Who we are and we have been autherised.
* expires: When the user will be expired.

5. copy the access_token

6. Create a new tab in postman.
*GET: http://localhost:28924/api/values
401 unauthorized problem. We can't just directly call this page. So:
Headers->
Key: Authorization 
Value: Bearer tokenfromclipboard

7. Get tge userId by using Microsoft.AspNet.Identity
 string userId = RequestContext.Principal.Identity.GetUserId();
SQL Server/Databases/aspnet..../Tables/dbo.AspNetUsers right click-> view data
Here is only one user, who is me. UserId is correct. It allows us to uniqly identify users.

8. Return Status messages by default
* 200 OK
* 401 Unauthorized
* 404 Can't find the page
* ~500 range crash

9. Return Status messages by us
Returning a HTTP action result.

Return type: IHttpActionResult Get()
return Ok(....) can be more useful, but need some documentation

Need to know more about this.
Leave it just IEnumerable..

10. Difference between MVC controller and API controller
MVC inherits from Controller
WebAPI inherits from ApiController

11.  Stage changes
Go to Team explorer / changes 