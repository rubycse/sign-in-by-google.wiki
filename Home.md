# Create Google Credential
Use [this instructions](https://developers.google.com/identity/sign-in/web/devconsole-project) to create google credential.

# Setup Property File
Create a file named `applications.properties` with following properties:

> gapi.clientId=YOUR_CLIENT_ID.apps.googleusercontent.com
>
> gapi.clientSecret=-YOUR_CLIENT_SECRET

# Run Application
> gradle clean jRW -Dprop.loc=PATH_TO_YOUR_PROPERTY_FILE