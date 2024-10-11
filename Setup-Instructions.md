## Getting Started
Before diving into the setup of the devcamper project, there are several essential services and tools that you need to sign up for and configure. These services provide the necessary API keys and credentials that are crucial for the application to function correctly. Additionally, having a tool like Postman will greatly enhance your ability to test and interact with the API endpoints effectively. Below, you will find detailed instructions on how to set up each of these services.

### Setup Geocoding Service

To enable location-based features in the DevCamper application, you'll need to integrate a geocoding service. The recommended provider for this is **MapQuest**. Follow the steps below to get started:

1. **Sign Up for MapQuest**: 
   - Visit the [MapQuest Developer Portal](https://developer.mapquest.com/) and click on the "Sign Up" button.
   - Fill out the required fields to create your free account. You may be asked to verify your email address.

2. **Create a New Application**:
   - Once you’ve logged into your MapQuest account, navigate to the "Applications" section of the dashboard.
   - Click on "Create a New Application." Here, you’ll need to provide a name and a brief description of your application.
   - After creating your application, you will be presented with an API key. This key is vital for making requests to the geocoding service and should be kept secure.

### Setup SMTP Service

To facilitate email communication (such as notifications, confirmations, etc.) within the application, you will need to set up an SMTP service. We recommend using **Mailtrap** for testing purposes:

1. **Sign Up for Mailtrap**: 
   - Go to [Mailtrap](https://mailtrap.io/) and click on the "Sign Up" button to create a free account.
   - Fill in your details and verify your email address to complete the registration process.

2. **Create a New Inbox**:
   - Once logged in, you will be taken to your Mailtrap dashboard. Here, click on "Create New Inbox."
   - This will generate SMTP credentials that include the host, port, username, and password. These credentials will be used in your application to send emails securely.

### Setup Postman

Postman is an essential tool for testing APIs. It allows you to send requests to your API endpoints and examine the responses, making it easier to debug and ensure everything is functioning correctly. To set up Postman:

1. **Download and Install Postman**: 
   - Go to the [Postman download page](https://www.postman.com/downloads/) and download the appropriate version for your operating system.
   - Follow the installation instructions provided on the website to install the application on your machine.

2. **Import the Postman Collection**:
   - Once Postman is installed, open the application. 
   - You will need to import the Postman collection provided in the `postman` directory of your DevCamper project. To do this, click on "Import" in the top-left corner of the Postman interface, then choose the collection file.
   - This collection contains predefined requests for testing various API endpoints of the DevCamper application. Make sure to review the collection and familiarize yourself with the endpoints.

By completing these prerequisite steps, you will have the necessary accounts and tools set up to begin working with the **DevCamper API**. If you encounter any issues during the setup process, please refer to the documentation or support resources provided by the respective services.

## Local Setup
- [Installation Guide](https://github.com/prasadhonrao/devcamper/wiki/Local-Installation-Guide)
- [Running the Application Locally](https://github.com/prasadhonrao/devcamper/wiki/Running-the-Application-Locally)
- [Environment Variables Setup for Local](https://github.com/prasadhonrao/devcamper/wiki/Environment-Variables-Setup-Local)

## Kubernetes Setup
- [Prerequisites for Kubernetes](https://github.com/prasadhonrao/devcamper/wiki/Kubernetes-Prerequisites)
- [Deploying on Kubernetes](https://github.com/prasadhonrao/devcamper/wiki/Deploying-on-Kubernetes)
- [Configuration Options for Kubernetes](https://github.com/prasadhonrao/devcamper/wiki/Kubernetes-Configuration)

## Cloud Deployment
- [Supported Cloud Platforms](https://github.com/prasadhonrao/devcamper/wiki/Cloud-Deployment-Platforms)
- [Deploying to Azure](https://github.com/prasadhonrao/devcamper/wiki/Deploying-to-Azure)
- [Deploying to AWS](https://github.com/prasadhonrao/devcamper/wiki/Deploying-to-AWS)
- [Deploying to Google Cloud](https://github.com/prasadhonrao/devcamper/wiki/Deploying-to-Google-Cloud)
- [Environment Variables for Cloud](https://github.com/prasadhonrao/devcamper/wiki/Environment-Variables-Setup-Cloud)

## Common Issues & Troubleshooting
- [Common Setup Issues](https://github.com/prasadhonrao/devcamper/wiki/Common-Setup-Issues)
