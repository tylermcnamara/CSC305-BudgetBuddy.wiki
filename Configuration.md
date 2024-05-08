
## Contents
1. <a href="#landing">Landing</a>
2. <a href="#login">Login</a>
3. <a href="#signup">Signup</a>
4. <a href="#setup">Setup</a>
5. <a href="#welcome">Welcome</a>
6. <a href="#transaction">Transaction</a>
7. <a href="#budget">Budget</a>
8. <a href="#subscription">Subscription</a>
9. <a href="#insight">Insight</a>
10. <a href="#setting">Setting</a>
11. <a href="#NPS">NPS</a>

<a name="landing"/>

## Landing

![Landing](https://i.imgur.com/XOYXuKD.png)

![LandingBlocks](https://i.imgur.com/MUcfIyC.png)

The initial screen that welcomes users, encouraging them to log in or sign up.

<a name="login"/>

## Login

![Login](https://i.imgur.com/lh4oyvY.png)

![LoginBlocks](https://i.imgur.com/yPcMB4m.png)

Enables existing users to authenticate and access their accounts securely by entering their credentials.

<a name="signup"/>

## Signup

![Signup](https://i.imgur.com/xlXZWZP.png)

![SignupBlocks](https://i.imgur.com/DTrTXgP.png)

Enables new users to create a Budget Buddy account by entering an email and creating a password.

<a name="setup"/>

## Setup

![Setup](https://i.imgur.com/bw5Vr6U.png)

![SetupBlocks](https://i.imgur.com/2r2Q7HT.png)

Prompts users to setup their account and collect information about them. Users must enter their full name, phone number, and annual income.

<a name="welcome"/>

## Welcome

![Welcome](https://i.imgur.com/jjFY5VE.png)

![WelcomeBlocks](https://i.imgur.com/CkkBPzT.png)

Displays a personalized welcome message upon successful login, and the user's account balances, including the value of their checkings account, their savings account, and the total, which is the collated form of checking and savings.

### Welcome Value Update

![plugIn](https://i.imgur.com/TapBoAm.png)

This block sets the values of the labels of total, checkings, and savings to the values stored and updates the cloud for every time the user logs into the app.

<a name="transaction"/>

## Transaction

![Transaction](https://i.imgur.com/fb6ZqPF.png)

![TransactionBlocks](https://i.imgur.com/JO3His8.png)

Allows users to view and add transactions, providing a comprehensive overview of their spending history.

### Transaction Registry

![TransactionRegistry](https://i.imgur.com/AXi0xeM.png)

Registering a transaction is done through inputs from the user, and communication/additions to the database. When a user clicks on the button to input a transaction, and enters the amount, category, date, and account of the transaction, the transaction is ready to be added.

Upon the click of the enter transaction button, the amount of the transaction is subtracted from the chosen account, and the transaction data is sent to the database packed as an object tied to the user ID of the user.

This object is labeled by a number that is 1 larger than the amount of logged transactions, and the number of logged transactions is updated. Once the transaction is added to the database, a function called update transactions is called, which adds all unadded transitions to the list of transactions within the app. 

### Payment Registry

![PaymentRegistry](https://i.imgur.com/3edFoDb.png)

Registering a payment is completed in a process nearly identical to registering a transaction. The only differences in this example is that the amount specified is instead added to the account of choice, and the category is specified as a payment.

### Whitespace Adjustment

![WhitespaceAdjustment](https://i.imgur.com/0ishClt.png)

<a name="budget"/>

In order to account for the differing character length of categories, whitespace adjustment must be made in the printing of the list of transactions in order for it to stay consistent.

The whitespace adjustment function has a differing whitespace length for each category, ensuring that transaction amounts displayed under the amount column will always be lined up. 

The solution is not perfect--whitespaces are uneven, and can change formatting based on the dimensions of the user's screen--but keeping them all in one row was table, as when values were split across multiple tables, transactions became hard to track.

## Budget

![Budget Empty](https://i.imgur.com/FcRFdYj.png)

![Budget Full](https://i.imgur.com/2l3quD4.png)

![Budget Blocks](https://i.imgur.com/lEdG73K.png)

Allows a user to generate a customized budget chart based on their individual needs, facilitating effective budget management.

### Graph/OpenAPI Connection

![GraphOpenAIConnection](https://i.imgur.com/o9txUfO.png)

The generation of a graph is done through the combination of both integrated APIs. After a user inputs their specifications for the generated graph, which is stored as separate strings, a ChatGPT call is made to generate a response in a specific format.

Through the combination of these specifications, and an engineered prompt that details the required format of the chart API call, ChatGPT generates a custom budget and formats it into a URL API call. This call is then made and returned as a png, then displayed in the app.

<a name="subscription"/>

## Subscription

![Subscription](https://i.imgur.com/vLdxQZL.png)

![SubscriptionBlocks](https://i.imgur.com/e2A5Jy7.png)

Manages recurring subscriptions, allowing users to add or delete existing subscriptions.

### Delete Subscription

![DeleteSubscription](https://i.imgur.com/EFjCr6Y.png)

The deletion a subscription is done through the removal of an object from a user's subscription list. The option to remove a subscription starts with a user traversing a dropdown list containing all of the user's active subscriptions. 

Once a subscription has been selected, the delete subscription function will iterate through all of the existing subscriptions until a matching subscription has been found. Once found, the object data is converted to null values, wiping the data from the database. 

### Refresh Subscriptions

![Refresh Subscriptions](https://i.imgur.com/X80GE57.png)

Updating subscriptions is called upon the deletion or addition of a subscription. The function loops through all existing subs according to a subscription tracking counter, and upon locating a subscription that exists (with a name, date, and amount), the function adds it to the display list.

The function also lists all existing subscriptions in the account3 list, which stores the name of all existing subscriptions (save for duplicate names) to keep a record of subscriptions by name in the app for certain functions, like input subscriptions (checking against duplicates).

### Input Subscriptions

![Input Subscriptions](https://i.imgur.com/J1Hfq8w.png)

Inputting Subscriptions is done through a very similar process as entering a transaction. Once a user specifies the monthly amount, name of the subscription, start date, and the account to be charged, the subscription is ready to entered.

Like a transaction, once the enter subscription button is pressed, the data is sent to the database as a cloud variable object under the user ID, and the list of subscriptions is refreshed to display the new subscription via the update subscriptions block. 

<a name="insight"/>

## Insight

![Insight](https://i.imgur.com/Teww2jP.png)

![InsightBlocks](https://i.imgur.com/kKEszU9.png)

Presents AI-driven insights and recommendations based on user data, allowing users to get answers to any budget/money management related questions. The tips tab posts regular tips relevant to budgeting and the question tab allows for user input questions.

<a name="setting"/>

## Setting

![Setting](https://i.imgur.com/INb3mpz.png)

![SettingBlocks](https://i.imgur.com/NxTVqTD.png)

Enables users to manage account details, including updating their name, phone number, and profile picture, which are summarily updated in the Firebase NoSQL database as necessary.

<a name="NPS"/>

## NPS

![NPS](https://i.imgur.com/CrtowkR.png)

![NPSBlocks](https://i.imgur.com/lYiiqAK.png)

Allows users to provide feedback and rate their experience with Budget Buddy.
