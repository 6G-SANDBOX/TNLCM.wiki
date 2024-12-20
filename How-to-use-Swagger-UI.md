# Login

The API set forth in the TNLCM is as follows:

![api](https://github.com/user-attachments/assets/f81d88ea-03ee-4500-bb88-3e65ce087a1d)

If it is the first time using the API it is necessary to create a user:

![register](https://github.com/user-attachments/assets/b6f22ae7-3dd9-4364-a129-fa6f4ab3c8cb)

Once the user has been created or if it has been previously created, add the user and its password in the Basic Authorization section of the **Authorize** box:

![basic_authorization](https://github.com/user-attachments/assets/bef270ca-6f7a-422f-8aab-0192255b33b3)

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

# Create Trial Network

Once logged into TNLCM, execute the POST request of the `trial-network` namespace:

![postRequest](https://github.com/user-attachments/assets/c09f364e-86c1-44d1-aba0-2aeef0b50ac2)

Fill in the following fields:

- `tn_id`: must start with a character and be at least 4 characters long. This field can be left blank, in which case a random value will be generated.
- `deployment_site`: must be one of the sites available in the [6G-Sandbox-Sites](https://github.com/6G-SANDBOX/6G-Sandbox-Sites) repository.
- `github_6g_library_reference_type`: you can specify a branch, tag, or commit of the 6G-Library repository.
- `github_6g_library_reference_value`: value corresponding to the type specified in the `github_6g_library_reference_type` field.
- `github_6g_sandbox_sites_reference_type`: you can specify a branch, tag, or commit of the 6G-Sandbox-Sites repository.
- `github_6g_sandbox_sites_reference_value`: value corresponding to the type specified in the `github_6g_sandbox_sites_reference_type` field.
- `descriptor`: descriptor file containing the definition of the trial network. To create a descriptor file, refer to the [Trial Network Descriptor Guide](https://github.com/6G-SANDBOX/TNLCM/wiki/Trial-Network-Descriptor-Guide) section.

# Deploy Trial Network

Once logged into TNLCM and the trial network has been created, execute the PUT request of the `trial-network` namespace:

![putRequest](https://github.com/user-attachments/assets/4c5fa9b5-06c0-4879-b079-b58b285ab71a)

Fill in the following fields:

- `jenkins_deploy_pipeline`: if nothing is specified, a pipeline will be created inside the TNLCM folder in Jenkins with the name `TN_DEPLOY_<tn_id>`. If specified, it will be checked if it exists in Jenkins and that there is nothing queued to execute.
- `tn_id`: the identifier of the trial network received in the [POST request](#create-trial-network).

# Destroy trial network

Once logged into TNLCM, the trial network has been created and the trial network has been deployed, execute the DELETE request to destroy a trial network:

![destroyDeleteRequest](https://github.com/user-attachments/assets/6c5a7945-17d8-4b92-a80d-6c64ce4036bc)

Fill in the following fields:

- `jenkins_destroy_pipeline`: if nothing is specified, a pipeline will be created inside TNLCM folder in Jenkins with the name TN_DESTROY_<tn_id>. If specified, it will be checked if it exists in Jenkins and that there is nothing queued to execute.
- `tn_id`: the identifier of the trial network received in the [POST request](#create-trial-network).

# Purge trial network

Once logged into TNLCM, the trial network has been created, deployed and destroyed, execute the DELETE request to purge a trial network:

![purgeDeleteRequest](https://github.com/user-attachments/assets/d2bbeec1-7866-49aa-a186-c2ffd00e8d20)

Fill in the following fields:

- `tn_id`: the identifier of the trial network received in the [POST request](#create-trial-network).
