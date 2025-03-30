This cli command can publish upto a max of 10 messages in one API call.
```
aws sqs send-message-batch \
    --queue-url https://sqs.us-east-1.amazonaws.com/571600845871/MainQueue \
    --entries file://messages.json
```
file: messages.json
Note: The Id should be unique.
```
[
        {"Id": "Batch-1", "MessageBody": "{\"message\": \"Hello world from batch-1!\"}"},
        {"Id": "Batch-2", "MessageBody": "{\"message\": \"Hello world from batch-1!\"}"},
        {"Id": "Batch-3", "MessageBody": "{\"message\": \"Hello world from batch-1!\"}"},
        {"Id": "Batch-4", "MessageBody": "{\"message\": \"Hello world from batch-1!\"}"},
        {"Id": "Batch-R5", "MessageBody": "{\"message\": \"Hello world from batch-1!\"}"},
        {"Id": "Batch-sd1", "MessageBody": "{\"message\": \"Hello world from batch-1!\"}"},
        {"Id": "Batch-df", "MessageBody": "{\"message\": \"Hello world from batch-1!\"}"},
        {"Id": "Batch-as1", "MessageBody": "{\"message\": \"Hello world from batch-1!\"}"},
        {"Id": "Batch-231", "MessageBody": "{\"message\": \"Hello world from batch-1!\"}"},
        {"Id": "Batch-hf1", "MessageBody": "{\"message\": \"Hello world from batch-1!\"}"}
]
```

## Steps to create cloudwatch alarm.
Refer : https://github.com/joshuamfrancis/Wikis/wiki/CloudWatch-Alarm-for-SQS 