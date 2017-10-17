### User management
The user management concerns users who wish to register an account with Sakura.
This constitutes client-side validation of data, and server-side registration and authentication of user credentials.
#### Client side operations
The client-side validation of user data is done by making use of two forms combined in a single modal window.
The two forms are used for **User account registration** and **User login authentication** and are invoked by clicking on the _Sign In_ Link on the top right side of the home page.
IMAGE

##### User account registration
The _Sign In_ validates each field entry with respect to the semantics of the field.
We show two forms below each with invalid data and with valid data.
IMAGE
IMAGE
We make use of parsley.js library (MIT License) 

##### User login authetication

#### Server side operations