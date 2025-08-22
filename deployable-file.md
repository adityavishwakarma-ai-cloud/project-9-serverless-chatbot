## 1️⃣ Folder Structure

```
project-9-serverless-chatbot/
│-- README.md
│-- lambda/
│   └── chatbot-handler.js       # Lambda function
│-- lex/
│   └── chatbot-config.json      # Lex bot configuration (intents, slots)
│-- dynamodb/
│   └── table-config.json        # DynamoDB table setup
│-- .gitignore
```

---

## 2️⃣ Lambda Function – `lambda/chatbot-handler.js`

```javascript
const AWS = require('aws-sdk');
const dynamoDB = new AWS.DynamoDB.DocumentClient();

exports.handler = async (event) => {
    console.log('Received event:', JSON.stringify(event, null, 2));

    const userId = event.userId;
    const userMessage = event.inputTranscript;

    let responseMessage = "Sorry, I didn't understand that.";

    try {
        // Simple intent handling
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

## 3️⃣ DynamoDB Table Setup – `dynamodb/table-config.json`

```json
{
  "TableName": "ChatbotSessions",
  "KeySchema": [
    { "AttributeName": "userId", "KeyType": "HASH" }
  ],
  "AttributeDefinitions": [
    { "AttributeName": "userId", "AttributeType": "S" }
  ],
  "BillingMode": "PAY_PER_REQUEST"
}
```

> To create the table via AWS CLI:

```bash
aws dynamodb create-table --cli-input-json file://dynamodb/table-config.json
```

---

## 4️⃣ Sample Lex Bot Configuration – `lex/chatbot-config.json`

```json
{
  "name": "Project9Chatbot",
  "intents": [
    {
      "name": "GreetingIntent",
      "sampleUtterances": [
        "Hello",
        "Hi",
        "Hey"
      ],
      "fulfillmentLambda": "arn:aws:lambda:<region>:<account-id>:function:ChatbotHandler"
    }
  ],
  "clarificationPrompt": {
    "maxAttempts": 2,
    "messages": [
      { "contentType": "PlainText", "content": "Sorry, I did not understand. Can you repeat?" }
    ]
  },
  "abortStatement": {
    "messages": [
      { "contentType": "PlainText", "content": "Sorry, I am unable to help right now." }
    ]
  },
  "locale": "en-US",
  "voiceId": "Joanna"
}
```

> Note: Replace `<region>` and `<account-id>` with your AWS account details.
> This file can be imported into AWS Lex via the console or CLI.

---

## 5️⃣ Deployment Steps

1. **Create DynamoDB table**

```bash
aws dynamodb create-table --cli-input-json file://dynamodb/table-config.json
```

2. **Deploy Lambda function**

```bash
zip -r chatbot-handler.zip lambda/
aws lambda create-function \
    --function-name ChatbotHandler \
    --runtime nodejs18.x \
    --role <IAM_ROLE_ARN> \
    --handler chatbot-handler.handler \
    --zip-file fileb://chatbot-handler.zip
```

3. **Create and configure AWS Lex bot**

* Import `lex/chatbot-config.json` into Lex console.
* Set the Lambda function as the fulfillment Lambda.
* Build and deploy the Lex bot.

4. **Test chatbot**

* Use Lex console or integrate with web/Slack.

5. **Monitor logs** via **CloudWatch**.


