The API set forth in the TNLCM is as follows:

![api](https://github.com/user-attachments/assets/aaf1442e-41b0-4b85-b9cc-0a70616e2528)

If it is the first time using the API it is necessary to create a user. A verification code is required, so it is necessary to enter a **valid email address** that can be accessed:

![requestVerificationToken](https://github.com/user-attachments/assets/d9538be2-10b8-44f1-a522-c6915a3ef34f)

Once the registration code is obtained in the email, proceed to the user registration using the email and the code previously employed:

![registerUser](https://github.com/user-attachments/assets/18c2c84a-05e9-4ee0-9559-d6a6ab49eaaa)

Once the user has been created or if it has been previously created, add the user and its password in the green **Authorize** box:

![addUser](https://github.com/user-attachments/assets/9cd96c03-7358-4fe1-9a2e-27b727259d7c)

Once the user has been added, an access token and its refresh token can be generated. This access token has a duration of one day (can be modified):

![obtainTokens](https://github.com/user-attachments/assets/3c02874c-2c4e-4bd4-a9b5-b931d0235d2e)

The next step is to add the token in the green **Authorize** box. It is required to put the word **Bearer**, a space and then the token. An example is shown:

![accessToken](https://github.com/user-attachments/assets/c6d8cab2-3e79-4cdd-b508-d39dcbe3e0e5)

Now, requests that involve having an access token can be made.

To create a Trial Network, the following endpoint must be used:

![createTN](https://github.com/user-attachments/assets/ee12e8e3-1d24-4a03-83c4-1b8c5e039c37)

Once created, it will return a tn_id that will be required to deploy it.

To deploy a trial network, the following endpoint must be used:

![startTN](https://github.com/user-attachments/assets/50097d53-d490-421f-8119-ddf64c708509)

If the access token expires, it can be refreshed by using the refresh token. The token in the green **Authorize** box must be updated with the refresh token and the post request must be made:

![refreshToken](https://github.com/user-attachments/assets/cd1b9aea-3c16-40c3-b6f2-83ee41818acc)

![updateAccessToken](https://github.com/user-attachments/assets/53c932bb-929b-4006-b87e-65db978964de)

When the request is made, it will return another access token that will need to be put back into the green **Authorize** box.
