#  Creating WebAPI with Authentication

## Update NuGet Packages
1. * Select All and unselect bootstrap 3.3.7
1. * Update these files and accept licens etc...

## Walk through the folders
* App_Start - RouteConfig: This is for MVC.
* App_Start - WebApiConfig: This is for WebAPI.
These are routing paths. If we have a domain name, then WebAPi routing. If not, then MVC routing.
* App_Start - IdentityConfig: Here is the UserValidator.