# 🤖 Project 9: Serverless Chatbot using AWS Lex, Lambda & DynamoDB

## 📌 Project Overview

This project demonstrates building a **serverless chatbot** using **AWS Lex** for conversational AI, **Lambda** for business logic, and **DynamoDB** for data storage.

Key highlights:

* Provides **interactive chatbot functionality**.
* Fully **serverless architecture** – no servers to manage.
* Integrates **AWS Lex, Lambda, and DynamoDB** for AI-driven conversations.
* Can be extended to multiple platforms (web, Slack, Alexa).

---

## 🛠️ Tech Stack / Tools Required

* **AWS Lex** (Conversational AI)
* **AWS Lambda** (Serverless compute)
* **Amazon DynamoDB** (Database for storing user sessions or logs)
* **AWS CLI / SDK**
* **Node.js / Python** (Lambda runtime)
* Optional: **AWS API Gateway** to expose chatbot on web

---

## 📂 Functional Requirements

* User sends a message to the chatbot.
* AWS Lex interprets user intent.
* Lambda function executes the required business logic.
* DynamoDB stores or retrieves session/user data.
* Response is sent back to the user.

---

## 📂 Non-Functional Requirements

* Scalable and **serverless architecture**.
* Secure access using **IAM roles**.
* **Low latency** response for real-time interaction.
* **Error handling** and logging using CloudWatch.

---

## 🔄 Project Flow

```
1. User sends a message to AWS Lex chatbot
       |
       v
2. Lex interprets message and identifies intent
       |
       v
3. Lex triggers AWS Lambda function
       |
       v
4. Lambda executes business logic:
       ├─ Reads/Writes data to DynamoDB
       └─ Processes response
       |
       v
5. Response sent back to AWS Lex
       |
       v
6. User receives response
```

---

## 📂 Folder Structure

```
project-9-serverless-chatbot/
│-- README.md
│-- lambda/
│   └── chatbot-handler.js      # Lambda function
│-- lex/
│   └── chatbot-config.json     # Lex bot configuration (intents, slots)
│-- dynamodb/
│   └── table-config.json       # DynamoDB table setup
│-- .gitignore
```

---

## 📝 Sample Lambda Function – `lambda/chatbot-handler.js`

```javascript
const AWS = require('aws-sdk');
const dynamoDB = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
    console.log('Received event:', JSON.stringify(event, null, 2));

    const userId = event.userId;
    const userMessage = event.inputTranscript;

    let responseMessage = "Sorry, I didn't understand that.";

    try {
        // Example: simple intent handling
        if (userMessage.toLowerCase().includes("hello")) {
            responseMessage = `Hello! How can I assist you today?`;
        }

        // Save conversation to DynamoDB
        await dynamoDB.put({
            TableName: "ChatbotSessions",
            Item: {
                userId: userId,
                message: userMessage,
                response: responseMessage,
                timestamp: new Date().toISOString()
            }
        }).promise();

        return {
            sessionAttributes: event.sessionAttributes,
            dialogAction: {
                type: "Close",
                fulfillmentState: "Fulfilled",
                message: {
                    contentType: "PlainText",
                    content: responseMessage
                }
            }
        };
    } catch (err) {
        console.error(err);
        throw new Error("Error processing message");
    }
};
```

---

## ⚡ Deployment Steps

1. **Create DynamoDB table**

```bash
aws dynamodb create-table \
    --table-name ChatbotSessions \
    --attribute-definitions AttributeName=userId,AttributeType=S \
    --key-schema AttributeName=userId,KeyType=HASH \
    --billing-mode PAY_PER_REQUEST
```

2. **Create Lambda function**

```bash
aws lambda create-function \
    --function-name ChatbotHandler \
    --runtime nodejs18.x \
    --role <IAM_ROLE_ARN> \
    --handler chatbot-handler.handler \
    --zip-file fileb://chatbot-handler.zip
```

3. **Configure AWS Lex bot**

* Create intents and link them to Lambda.
* Deploy Lex bot.

4. **Test chatbot**

* Use AWS Lex console or integrate with web/Slack.

5. **Monitor logs** via CloudWatch.

---

## 📝 Resume Highlights

**Objective**
Built a **serverless chatbot** using AWS Lex, Lambda, and DynamoDB.

**Key Achievements**

* Implemented **conversational AI** for real-time responses.
* Stored **session data and conversation history** in DynamoDB.
* Fully **serverless architecture**, scalable and cost-efficient.

**Impact**
✅ Automated user interaction without server management.
✅ Real-time, AI-driven responses for improved UX.
✅ Demonstrated cloud-native application architecture.

---

## 🔗 Repository Link

```md
https://github.com/<your-username>/project-9-serverless-chatbot
```
