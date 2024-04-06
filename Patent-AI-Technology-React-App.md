Welcome to the Patent AI Technology (PAT) React App documentation this will provide an overview of how to set up the application and its features.

# React App
![image](https://github.com/zesutton2619/PAT/assets/93284379/73aee1f7-58e4-4385-883d-f1361cc39a26)
![image](https://github.com/zesutton2619/PAT/assets/93284379/dd3552a5-8dff-4291-b6c3-0ecffc870d24)

## Contents
1. 

## Introduction
The PAT React App is designed to provide users with a nice GUI to interact with our PAT API. It utilizes React and Tailwind CSS to create an innovative
design that seamlessly integrates with our API. 

## Getting Started
To set up the PAT React App locally on your machine, follow these steps:

Clone the Repository:

1. Clone the PAT React App repository from GitHub to your local machine using the following command:
```bash
git clone -b frontend https://github.com/your_username/pat-repo.git PAT
```
2. Navigate to the Project Directory:

Change directory to the cloned repository:
```bash
cd PAT
```
```bash
npm install
```
```bash
cd client
```
```bash
npm install
```
4. Start the development server:
```bash
npm start
```

## Access the Application:

Start the Flask server by following the directions [here](https://github.com/zesutton2619/PAT/wiki/Patent-AI-Technology-(PAT)-API-Documentation) then once the development server is running, you can access the PAT React App by opening a web browser and navigating to http://localhost:3000. That's it! You've successfully set up the PAT React App locally on your machine. You can now start exploring its features and functionality.

## Features

### Home Text in Top Nav Bar
Whenever you click the Home text in the top navigation bar you will be taken to the home screen.

### Our Team Text in Top Nav Bar
This takes you to a new page where you can learn more about the team that built this project

### About Pat Text in Top Nav Bar
This redirects you to the GitHub repository where you can find information about the project. 

### Upload Patent:
To upload a patent to be compared directly to another patent or a general list of the same category of patents select the "Choose a file" button in the Upload Patent container and select the patent to upload. 

### Add Patent:
To upload a patent to be directly compared to the first patent you selected in the Upload Patent container, click the "Choose a file" button in the Add Patent container and select the patent you want to upload. 

### Select Category:
To select which category of patents the patent that was uploaded to the Upload Patent container is compared to select a category from the dropdown in the Select Category container. 

### Eagle Hacks Text in Top Nav Bar
This takes you to a new page where you can learn more about Eagle Hacks 2024 and more information based on this project's event.

### Direct Compare:
Compares the uploaded patent and additional patent and provides more accurate results pertaining to the comparison.

### General Compare:
Compares the uploaded patent and the select category of patents for a more general analysis pertaining to the comparison.

### Talk to PAT:
Allows for a conversation with PAT, a patent AI chatbot specifically designed to help better understand similarities between selected patents.

### Syntax Similarity Result
Shows the percentage of similarities in syntax to selected patents.

### Context Similarity Result
Shows the percentage of contextual similarities in selected patents.

### Most Similar Patent Found
Shows the file name of the most similar patent found.

### Patent Manager
Allows for changing the patents under each patent category, as well as 

### Upload Patent:
To upload a patent to be compared directly to another patent or a general list of the same category of patents select the "Choose a file" button in the Upload Patent container and select the patent to upload. 

### Add Patent:
To upload a patent to be directly compared to the first patent you selected in the Upload Patent container, click the "Choose a file" button in the Add Patent container and select the patent you want to upload. 

### Select Category:
To select which category of patents the patent that was uploaded to the Upload Patent container is compared to select a category from the dropdown in the Select Category container. 

### Eagle Hacks Text in Top Nav Bar
This takes you to a new page where you can learn more about Eagle Hacks 2024 and more information based on this project's event.

### Direct Compare:
Compares the uploaded patent and additional patent and provides more accurate results pertaining to the comparison.

### General Compare:
Compares the uploaded patent and the select category of patents for a more general analysis pertaining to the comparison.

### Talk to PAT:
Allows for a conversation with PAT, a patent AI chatbot specifically designed to help better understand similarities between selected patents.

### Syntax Similarity Result
Shows the percentage of similarities in syntax to selected patents.

### Context Similarity Result
Shows the percentage of contextual similarities in selected patents.

### Most Similar Patent Found
Shows the file name of the most similar patent found.

### Patent Manager
Allows for management of patents within the program's database.
**File List:** Displays the patents within the selected category.
**Select File:** Allows for a patent to be selected and displayed.
**Upload File:** Allows for a new patent to be uploaded to PAT.
**Select Category:** Choose the category that will display patents in the File List.
**Submit Patent:** Submits the uploaded patent.
**Refresh:** Refreshes the page and displays the newly added file (if a file was added).

### Patent Viewer
Allows for viewing of selected patents.

### Footer
Allows for easy navigation to each component of PAT.


