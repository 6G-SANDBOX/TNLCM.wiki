A service has been implemented in OpenNebula that deploys the complete toolkit: MinIO, Jenkins, and TNLCM.

## Adding the 6G-SANDBOX Marketplace

You must add the project's [6G-SANDBOX Marketplace](https://marketplace.mobilesandbox.cloud:9443/) to OpenNebula's Sunstone.

To do this, follow these steps:

1. Navigate to the **Storage - Marketplaces** section.
2. Click on the **+** icon to add a new marketplace.
3. Fill in the fields as follows:
   - **Name**: choose any name you prefer.
   - **Description**: provide a description of your choice.
   - **Endpoint URL for marketplace**: use the following URL (don’t forget the trailing slash):  
     `https://marketplace.mobilesandbox.cloud:9443/`
   - **Storage backend**: select `OpenNebula.org Marketplace`.
4. Click **create**.

Once the marketplace has been added, wait for the apps to become available. By default, this process usually takes 600 seconds.

## Importing the Toolkit

After the apps are available, search for the one named `6G-Sandbox Toolkit` of type `SERVICE`.

1. Select the service.
2. Import it into the desired datastore.
3. Wait until the images are fully available.

## Instantiating the Service

Once the service is ready, instantiate it by filling in the required fields.

## Configuring Jenkins for Trial Networks Deployment

The Jenkins virtual machine generates an SSH key that needs to be added to the OpenNebula user responsible for deploying trial networks. To obtain this SSH key:

1. Access the **Template** section of the Jenkins VM in Sunstone.
2. Locate the field called `SSH_KEY` and retrieve its value.

Add this SSH key to the corresponding OpenNebula user to enable proper deployment functionality.
