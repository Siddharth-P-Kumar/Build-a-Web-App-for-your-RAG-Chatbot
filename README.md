<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Web App for your RAG Chatbot

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-rag-webapp)

**Author:** siddharthpk nextwork  
**Email:** siddharthpknextwork@gmail.com

---

## Building a RAG Chatbot with a Web Interface

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-rag-webapp_oiuhgiuh)

---

## Introducing Today's Project!

In this project, I will demonstrate how to build a fully functional web app that allows users to chat with a RAG chatbot. I'm doing this project to learn how to set up and configure AWS services like Amazon Bedrock and Amazon S3 for RAG, clone and customize a web app, connect the app's frontend to my chatbot via an API using FastAPI, and run and test the web app.

### Tools and concepts

Services I used were Amazon Bedrock, Amazon S3, AWS IAM, and FastAPI. Key concepts I learned include configuring AWS services for RAG, creating a RAG chatbot, and building and customizing a web app with a chat interface.

### Project reflection

This project took me approximately 2 hours. The most challenging part was troubleshooting and resolving the missing MODEL_ID environment variable error that prevented direct AI model communication. It was most rewarding to successfully resolve that error and to completely redesign the web app's frontend with a sleek, modern, dark-themed design, rounded and color-coded chat bubbles, and subtle message animations.

I chose to do this project today because I wanted to leverage AWS AI services, specifically Amazon Bedrock and Amazon S3, to build a fully functional RAG chatbot web app. I was also keen to explore frontend customization, especially using AI tools like ChatGPT for design, to create a unique user experience like the "cupcake chat" theme. This project met my goals by allowing me to successfully set up and configure AWS services, work with AI and RAG, and build and customize a web app with an interactive chat interface. It was particularly rewarding to see my customized frontend come to life and to troubleshoot challenges like the missing MODEL_ID environment variable, which deepened my understanding of the application's architecture.

---

## Chatbot setup

I created a Knowledge Base to act as my chatbot's personal library, storing all the information it needs to answer questions. This is important because it allows my RAG chatbot to answer questions based on specific documents rather than just general knowledge.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-rag-webapp_c1d2e3f4)

---

## Setting Up the API

To run the API, I had to install requirements like fastapi, boto3, dotenv, and os. These packages are important because fastapi is the web framework for building the API, boto3 connects the app to AWS services like Bedrock, and dotenv and os handle environment variables for configuration and security.

A virtual environment helps you manage project-specific dependencies without interfering with other Python projects on your system. This is important for this project because the web app you're building will rely on specific Python packages and versions (like FastAPI and boto3). By using a virtual environment, you ensure that these packages are installed only for this project, creating a clean and consistent development environment and preventing potential conflicts with other projects or your system's global Python installation.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-rag-webapp_a8b9c0d1)

---

## Breaking down the API

In our web app, we need an API because it acts as the bridge between the frontend (what you see and interact with in your browser) and the backend (where the actual RAG chatbot logic and AWS Bedrock integration live). It allows the web app to send your questions to the RAG chatbot and receive its answers, making the entire interactive experience possible.

Our API has two main routes: the root route (/) which provides a welcome message, and the query route (/bedrock/query) which handles questions for our chatbot. In general, routes help us define specific paths or URLs that our API can respond to. They act like a map, directing incoming requests to the correct function or piece of code within our API, allowing different functionalities to be accessed through distinct web addresses.

---

## Testing the API

When I visited the root endpoint, I saw {"message": "Welcome to your RAG chatbot API!"}. This confirms that my API is running correctly and the root endpoint is working.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-rag-webapp_i6j7k8l9)

---

## Troubleshooting the API

### My second endpoint had errors!

To fix the Parameter Failed error, I had to add the AWS_REGION, KNOWLEDGE_BASE_ID, and MODEL_ARN environment variables to a .env file. Doing this helps the API correctly identify and connect to my Bedrock Knowledge Base and AI model, ensuring that sensitive configuration details are managed securely and separately from the code.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-rag-webapp_s9t0u1v2)

---

## Running the Web App

The difference between the API and the web app for the user is that the API (defined in main.py) provides the backend functionality and endpoints for the chatbot, allowing programmatic interaction. The web app (run via web_app.py) is the user-facing interface that integrates with this API, offering a visual chat interface and additional features like toggling RAG on or off. Essentially, the API is the engine, and the web app is the car that lets you drive it.

The web app has the ability to switch between using Retrieval-Augmented Generation (RAG) with the Knowledge Base and talking directly to the AI model. When I asked the same question ("Who is NextWork?") with the "Talk to AI directly" option enabled, the chatbot did not provide a response, indicating that it bypassed the Knowledge Base and was attempting to use its general knowledge, which in this case, resulted in no immediate answer. This new functionality allows for testing the chatbot's behavior with and without RAG.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-rag-webapp_v1w2x3y4)

---

## Breaking down the Web App

When a user sends a chat message through the web interface (handled by web_app.py), the frontend sends this message as a request to the backend API. The main.py file defines this API, specifically the /bedrock/query endpoint, which receives the user's question. The backend then uses the configured AWS_REGION, KNOWLEDGE_BASE_ID, and MODEL_ARN (from your .env file) to interact with Amazon Bedrock and your Knowledge Base. The AI model processes the query and generates a response, which is then sent back through the backend API to the frontend (web_app.py), finally displaying the chatbot's answer to the user.

web_app.py extends the API by integrating it into a full web application, providing a user interface to interact with the chatbot. While main.py defines the core API endpoints for the chatbot, web_app.py is the entry point for running the entire web app, allowing you to access the chatbot through a web interface and test features like enabling or disabling RAG.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-rag-webapp_i5j6k7l8)

---

## Customizing the Frontend

I want to experiment with customizing the frontend because it allows me to personalize the user interface of my RAG chatbot and explore how to modify the visual presentation of the application. This is possible because as long as the API endpoints stay the same, the frontend (what the user sees) can be changed independently of the backend (how the application processes requests and interacts with the Knowledge Base). The web app's frontend sends requests to the existing FastAPI API, so a new design can still communicate with the same backend logic.

My customized interface now features a delightful "cupcake chat" theme! This whimsical design incorporates soft pastel colors, cupcake-shaped chat bubbles, and playful animations that make interacting with the chatbot a sweet experience.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/ai-rag-webapp_cust24680)

---

---
