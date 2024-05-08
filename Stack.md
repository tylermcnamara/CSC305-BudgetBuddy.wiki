
## Contents
1. <a href="#frontend">Front-End Design</a>
2. <a href="#backend">Back-End Connections</a>
3. <a href="#api">Web API Calls</a>
3. <a href="#cloud">Cloud Functions</a>

![FullStack](https://i.imgur.com/8rcM2Ka.png)

## Project Stack Overview

Budget Buddy  makes use of a modern stack combining front-end design, back-end infrastructure, web API integration, and cloud functions to deliver its functionality efficiently. Here's a breakdown of the technologies and services used in each component:

<a name="frontend"/>

## Front-End Design

The front-end makes use of HTML, CSS, and Javascript, Thunkable, and includes a <a href="https://tylermcnamara.github.io/CSC305-BudgetBuddy/">console administrator site</a>, the mobile Thunkable interface, and the desktop Thunkable interface. The app was developed using Thunkable, a rapid UI prototyping tool that utilizes block-based coding and compiles to React Native. 

Thunkable enables rapid prototyping and development of mobile interfaces, allowing for the creation of intuitive user interactions and a seamless user experience in a short period of time, and makes up the brunt of the front-end of Budget Buddy. In addition, all GUI elements were designed in Clip Studio Paint and uploaded and hosted on Thunkable. 

<a name="backend"/>

## Back-End Design

The back-end of the database of Budget Buddy is powered by Google Firebase, leveraging its NoSQL Firebase Realtime Database to store user data in the form of JSON objects. Firebase provides real-time data synchronization, authentication, and cloud storage, enabling scalable and reliable back-end operations for the Budget Buddy application.

The back-end of the website makes use of Github Pages and Github Web Server to host the HTML and CSS. The back-end of the app includes web-server application calls to both the OpenAI API, based off ChatGPT 3.0, to power our AI insights and chat features, as well as to build our budget graphs, which we prompt to build a budget based off the format of QuickChart API's budget building code.

<a name="api"/>

## Web API Calls

Budget Buddy integrates with two external web APIs to enhance its functionality:

* **QuickChart.io:** Used to generate customized charts (e.g. pie charts, bar charts) for visualizing budget breakdowns based on user data
* **OpenAI's Gpt-3.5:** Integrated for AI-driven budgeting tips and personalized financial guidance. the GPT-3.5 model responds to budgeting-related queries, providing valuable insights and recommendations to users

<a name="cloud"/>

## Cloud Functions

Budget Buddy incorporates a singular cloud function for the automation of subscription renewal:

* **Subscription Renewal Check:** A cloud function is used to calculate if a subscription has reached or passed the 30-day mark for renewal. This function triggers upon the opening of the app, iterating through all existing subscriptions tied to active user