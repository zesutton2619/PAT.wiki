Welcome to the Patent AI Technology (PAT) API documentation. This page provides an overview of the functionality and usage of the PAT API, including its various endpoints and underlying processes.

## Content
1. [Introduction](https://github.com/zesutton2619/PAT/wiki/_new#introduction)
2. [Getting Started](https://github.com/zesutton2619/PAT/wiki/_new#getting-started)
3. [Enpoints](https://github.com/zesutton2619/PAT/wiki/_new#endpoints)
4. [Usage Examples](https://github.com/zesutton2619/PAT/wiki/_new#usage-examples)
5. [Additional Information](https://github.com/zesutton2619/PAT/wiki/_new#additional-information)
6. [Contributors](https://github.com/zesutton2619/PAT/wiki/_new#contributors)

## Introduction
The PAT API is designed to provide users with access to patent-related functionalities, including retrieving, processing, comparing, and analyzing patent documents. It utilizes various libraries and tools in Python to achieve these tasks efficiently.

## Getting Started

Sure, I can help you draft a Wiki page for your GitHub repository. Below is a suggested structure and content for your Wiki page:

Patent AI Technology (PAT) API Documentation
Welcome to the Patent AI Technology (PAT) API documentation. This page provides an overview of the functionality and usage of the PAT API, including its various endpoints and underlying processes.

Introduction
The PAT API is designed to provide users with access to patent-related functionalities, including retrieving, processing, comparing, and analyzing patent documents. It utilizes various libraries and tools in Python to achieve these tasks efficiently.

Getting Started
To use the PAT API, you need to set up the environment and install the required dependencies. Follow the steps below to get started:

Clone the Repository: Clone the PAT repository from GitHub to your local machine.

```bash
git clone https://github.com/your_username/pat-api.git
```

Install Dependencies: Install the necessary Python libraries using pip.

```bash
pip install -r requirements.txt
```
Set Up Environment Variables: Create a .env file in the root directory of the repository and configure environment variables, including the OpenAI API key and encryption key.

```dotenv
PAULO_OPENAI_API_KEY=your_openai_api_key
KEY=your_encryption_key
```
Run the Application: Start the Flask application to run the PAT API.

```bash
python app.py
```

## Endpoints
The PAT API exposes the following endpoints:

* /retrieve_patents: Retrieve patents as a zip file.
* /remove_zipfile: Remove the generated zip file.
* /calculate-similarities: Calculate similarities between patents.
* /upload_patent: Upload a patent file for processing.
* /start_chat: Start a chat session with the PAT assistant.
* /send_message: Send a message to the PAT assistant during a chat session.

## Usage Examples
### Retrieve Patents
To retrieve patents as a zip file, send a GET request to the /retrieve_patents endpoint.

Example:

```bash
curl -X GET http://localhost:5000/retrieve_patents
```
### Upload Patent
To upload a patent file for processing, send a POST request to the /upload_patent endpoint with the file attached.

Example:

```bash
curl -X POST -F "file=@/path/to/patent.pdf" http://localhost:5000/upload_patent
```
### Start Chat
To start a chat session with the PAT assistant, send a GET request to the /start_chat endpoint.

Example:

```bash
curl -X GET http://localhost:5000/start_chat
```

## Additional Information
For more details on each endpoint and its parameters, refer to the source code and documentation provided in the repository.

## Contributors
* Zachary Sutton ([@zesutton2619](https://github.com/zesutton2619))
* Paulo Drefahl ([@PauloDrefahl](https://github.com/PauloDrefahl))
* Kevin Kostage ([@Keko787](https://github.com/Keko787))
* Gregory Bateham ([@gdxbs](https://github.com/gdxbs))
