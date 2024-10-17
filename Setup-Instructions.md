## Table of Contents

- [Getting Started](#getting-started)
  - [Setup Geocoding Service](#setup-geocoding-service)
    - [Sign Up for MapQuest](#sign-up-for-mapquest)
    - [Create a New Application](#create-a-new-application)
  - [Setup SMTP Service](#setup-smtp-service)
    - [Sign Up for Mailtrap](#sign-up-for-mailtrap)
    - [Create a New Inbox](#create-a-new-inbox)
  - [Setup Postman](#setup-postman)
    - [Download and Install Postman](#download-and-install-postman)
    - [Import the Postman Collection](#import-the-postman-collection)
- [Local Setup](#local-setup)
  - [Prerequisites](#prerequisites)
  - [Clone the Repository](#clone-the-repository)
  - [API Server Setup](#api-server-setup)
    - [Install Dependencies](#install-dependencies)
    - [Configure Environment Variables](#configure-environment-variables)
    - [Start the API Server](#start-the-api-server)
  - [UI Setup](#ui-setup)
    - [Install UI Dependencies](#install-ui-dependencies)
    - [Configure API Endpoint](#configure-api-endpoint)
    - [Start the UI Development Server](#start-the-ui-development-server)
    - [Verify the Setup](#verify-the-setup)
- [Kubernetes Setup](#kubernetes-setup)
  - [Prerequisites for Kubernetes](#prerequisites-for-kubernetes)
  - [Deploying on Kubernetes](#deploying-on-kubernetes)
  - [Configuration Options for Kubernetes](#configuration-options-for-kubernetes)
- [Cloud Deployment](#cloud-deployment)
  - [Supported Cloud Platforms](#supported-cloud-platforms)
  - [Deploying to Azure](#deploying-to-azure)
  - [Deploying to AWS](#deploying-to-aws)
  - [Deploying to Google Cloud](#deploying-to-google-cloud)
  - [Environment Variables for Cloud](#environment-variables-for-cloud)
- [Common Issues & Troubleshooting](#common-issues--troubleshooting)
  - [Common Setup Issues](#common-setup-issues)

---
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

---

## Local Setup

### Prerequisites

Before starting, make sure you have the following installed on your machine:

- **Node.js**: Download and install Node.js from [here](https://nodejs.org/).
- **MongoDB**: Ensure that MongoDB is installed and running on your local machine. You can find installation instructions [here](https://docs.mongodb.com/manual/installation/) or you can use below instructions to create an instance using Docker.

### Install MongoDB

```bash
docker run -d -p 27017:27017 --name devcamper-db \
-e MONGO_INITDB_ROOT_USERNAME=admin \
-e MONGO_INITDB_ROOT_PASSWORD=password \
mongo
```

### Clone the Repository

Start by cloning the devcamper repository to your local machine:

```bash
git clone https://github.com/prasadhonrao/devcamper
cd devcamper
cd api
```

### API Server Setup


#### Install Dependencies

Once inside the `api` directory, run the following command to install the necessary dependencies for the API server:

```bash
npm install
```

This will download all the packages listed in the `package.json` file.

#### Configure Environment Variables

Create a `.env` file in the root of the `api` directory and add the following environment variables. Replace the placeholders with your actual values:

```env
# Server configuration
port=5000
node_env=development

# Database configuration
mongodb_host=localhost
mongodb_port=27017
mongodb_username=''  # Leave empty if you are not using authentication
mongodb_password=''  # Leave empty if you are not using authentication
mongodb_db_name=devcamper-db
mongodb_db_param=''  # Additional parameters if required

# Geocoder configuration
geocoder_provider=mapquest
geocoder_api_key=<your_api_key>  # Get your API key from https://developer.mapquest.com/

# File upload configuration
file_upload_path=./public/uploads
max_file_upload=1000000  # Maximum file upload size in bytes

# JWT configuration
jwt_secret=<your_secret>  # The secure key generated in Step 5
jwt_expire=30d  # JWT expiration time
jwt_cookie_expire=30  # Expiration time for cookies in days

# Email configuration
smtp_host=<host_name>  # Example: smtp.mailtrap.io
smtp_port=<host_port>  # Example: 2525
smtp_email=<your_email>  # Your Mailtrap email
smtp_password=<your_password>  # Your Mailtrap password
from_email=<your_email>  # Email address to send emails from
from_name=<your_name>  # Name to display in the sender field
```

### Seed the Database

Run the following command to seed the database with bootcamps, courses, and users.

```bash
node run data:import
```

### Validate the Data in MongoDB Compass

1. Open MongoDB Compass and connect
2. Select the `devcamper-db` database
3. Verify that the `bootcamps`, `courses`, and `users` collections have been created and populated with data.

#### Start the API Server

To start the API server in development mode, run:

```bash
npm run dev
```

For production mode, run:

```bash
npm start
```

### Cleanup the Database

Run the following command to delete all data from the database. This will remove all bootcamps, courses, and users.

```bash
node run data:delete
```

Once the server starts successfully, it should be accessible at `http://localhost:5000`.

### UI Setup

#### Install UI Dependencies

Navigate to the 'ui' directory and install the necessary dependencies for the front-end application using npm:

```bash
cd ui
npm install
```

This command will download all the packages listed in the `package.json` file, which are required to run the UI.

#### Configure API Endpoint

Before starting the UI, you need to configure the API endpoint that the front-end application will communicate with. Open the `.env` file (or create one if it doesn't exist) in the root of the `ui` directory and add the following variable:

```env
REACT_APP_DEVCAMPER_BASE_API_URI=http://localhost:5000/api/v1
```

Make sure to replace `http://localhost:5000` with the actual URL of your API if it differs.

#### Start the UI Development Server

To run the front-end application in development mode, use the following command:

```bash
npm start
```

This command will start the React development server, and the application should automatically open in your default web browser at `http://localhost:3000`.

#### Verify the Setup

Once the UI is running, verify that it can communicate with the API. You can do this by checking if the application displays data fetched from the API. If everything is configured correctly, you should see the bootcamp listings or any other relevant data.

---

## Kubernetes Setup
- [Prerequisites for Kubernetes](https://github.com/prasadhonrao/devcamper/wiki/Kubernetes-Prerequisites)
- [Deploying on Kubernetes](https://github.com/prasadhonrao/devcamper/wiki/Deploying-on-Kubernetes)
- [Configuration Options for Kubernetes](https://github.com/prasadhonrao/devcamper/wiki/Kubernetes-Configuration)

---

## Cloud Deployment
- [Supported Cloud Platforms](https://github.com/prasadhonrao/devcamper/wiki/Cloud-Deployment-Platforms)
- [Deploying to Azure](https://github.com/prasadhonrao/devcamper/wiki/Deploying-to-Azure)
- [Deploying to AWS](https://github.com/prasadhonrao/devcamper/wiki/Deploying-to-AWS)
- [Deploying to Google Cloud](https://github.com/prasadhonrao/devcamper/wiki/Deploying-to-Google-Cloud)
- [Environment Variables for Cloud](https://github.com/prasadhonrao/devcamper/wiki/Environment-Variables-Setup-Cloud)

---

## Common Issues & Troubleshooting
- [Common Setup Issues](https://github.com/prasadhonrao/devcamper/wiki/Common-Setup-Issues)
