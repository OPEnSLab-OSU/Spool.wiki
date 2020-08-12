Spool uses Auth0 to do user and API authentication. If you are setting up your own instance of Spool with different users than the OPEnS Lab Spool instance, you will need to set up an Auth0 domain to handle authentication.

## Creating an Auth0 account

You can create an Auth0 account by going to https://auth0.com and clicking "Sign Up" in the upper right corner. Auth0 will walk you through everything you need to do to create an account.

## Setting up your Auth0 Tenant

In your auth0 management dashboard click "APIs" in the left sidebar menu. Click "Create API" and input and name and identifier for your API. We recommend using "Spool Production" for the name and the domain of your spool instance as the identifier. Leave the signing algorithm as RS256. Click "Create."

Now click "Applications" in the left sidebar menu. Click "Create Application," input a name (like "Spool Production Front End") and select "Single Page Web Application." 

In your new application write down the client id, you'll need it later.

Then click "Settings." Add the domain name of your Spool server in "Allowed Callback URLs" and "Allowed Logout URLs" (e.g. https://spool.open-sensing.org).

## Information to keep track of for Spool

To configure spool you'll need your Auth0 tenant domain, the client id for the application you created, your API identifier, and your Spool server domain.