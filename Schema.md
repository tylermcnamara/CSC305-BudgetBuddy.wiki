
## Contents
1. <a href="#schema">Schema Overview</a>
2. <a href="#profile">User Profile</a>
2. <a href="#profields">Profile Fields</a>
2. <a href="#transfields">Transaction Fields</a>

<a name="schema"/>

## Budget Buddy Schema

Budget Buddy is hosted on Firebase and utilizes a NoSQL database to store user-specific data and transaction details. Each user is uniquely identified within the Realtime Database by a user ID. User data is organized as unnstructured JSON objects under the respective user IDs, allowing for efficient retrieval and management of financial information.

<a name="profile"/>

## User Profile

The user profile contains essential information about each user, including personal details and financial metrics:

```json
{
  "<user_id>": {
    "name": "John Doe",
    "phoneNumber": "1234567890",
    "email": "johndoe@example.com",
    "image": "https://example.com/profile.jpg",
    "income": 50000,
    "checking": 2500,
    "saving": 10000,
    "total": 12500,
    "nps": 8.5,
    "transaction": [
      "1": {
        "account": "checking",
        "amount": 50,
        "date": "May 5, 2024",
        "name": "entertainment"
      },
      "2": {
        "account": "saving",
        "amount": 1000,
        "date": "May 7th, 2024",
        "name": "medical"
      },
      // Additional transactions...
    ]
    "subscription": [
      "1": {
        "account": "checking",
        "amount": 20,
        "date": "May 5, 2024",
        "name": "Netflix"
      },
      // Additional subscriptions...
    ]
  }
}
```

<a name="profields"/>

![ProfileFields](https://i.imgur.com/tRDz31U.png)

## Profile Fields
* **name:** User's full name
* **phoneNumber:** User's phone number
* **email:** User's email address
* **image:** URL of the user's profile picture
* **income:** User's annual income
* **checking:** Current balance in the checking account
* **saving:** Current balance in the savings account
* **total:** Combined balance of all accounts
* **nps:** Net Promoter Score, a measure of user satisfaction
* **transaction:** Array of transaction objects
* **subscription:** Array of subscription objects

<a name="Transfields"/>

![TransactionFields](https://i.imgur.com/Pl1yXg3.png)

## Transaction Fields
* **number label:** Unique identifier for the transaction/subscription (auto-incremented)
* **account:** Account charged in transaction
* **amount:** Transaction amount (taken from account)
* **date:** Date of transaction/subscription sign up date
* **name:** Description or category of the transaction

