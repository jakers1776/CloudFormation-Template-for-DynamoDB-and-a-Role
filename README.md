# DynamoDB CloudFormation Template

A CloudFormation template to deploy a DynamoDB table with an IAM role that has full access to it.

## 📋 What's Included

- DynamoDB table with configurable name
- IAM role with full DynamoDB permissions
- Pay-per-request billing (no capacity planning needed)
- Point-in-time recovery enabled
- Comprehensive CloudFormation outputs

## 🚀 Quick Start

### Prerequisites

- AWS CLI installed and configured
- Appropriate AWS permissions to create DynamoDB tables and IAM roles

### Deploy the Stack

```bash
aws cloudformation create-stack \
  --stack-name my-dynamodb-stack \
  --template-body file://template.yaml \
  --parameters ParameterKey=TableName,ParameterValue=MyAppTable \
  --capabilities CAPABILITY_NAMED_IAM
```

### Check Deployment Status

```bash
aws cloudformation describe-stacks --stack-name my-dynamodb-stack
```

### Delete the Stack

```bash
aws cloudformation delete-stack --stack-name my-dynamodb-stack
```

## 📝 Template Structure

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| TableName | String | MyDynamoDBTable | Name of the DynamoDB table |

### Resources

- **DynamoDBTable**: The DynamoDB table with:
  - Partition key: `id` (String)
  - PAY_PER_REQUEST billing mode
  - Point-in-time recovery enabled

- **DynamoDBFullAccessRole**: IAM role that can:
  - Be assumed by Lambda and EC2 services
  - Perform all DynamoDB operations on the table
  - Access table indexes

### Outputs

- `TableName`: Name of the created table
- `TableArn`: ARN of the table
- `RoleArn`: ARN of the IAM role
- `RoleName`: Name of the IAM role

## 🔧 Customization

### Change the Partition Key

Modify the `AttributeDefinitions` and `KeySchema` sections:

```yaml
AttributeDefinitions:
  - AttributeName: userId
    AttributeType: S
KeySchema:
  - AttributeName: userId
    KeyType: HASH
```

### Add a Sort Key

```yaml
AttributeDefinitions:
  - AttributeName: id
    AttributeType: S
  - AttributeName: timestamp
    AttributeType: N
KeySchema:
  - AttributeName: id
    KeyType: HASH
  - AttributeName: timestamp
    KeyType: RANGE
```

### Switch to Provisioned Billing

```yaml
BillingMode: PROVISIONED
ProvisionedThroughput:
  ReadCapacityUnits: 5
  WriteCapacityUnits: 5
```

### Add More Services to AssumeRole Policy

```yaml
Principal:
  Service:
    - lambda.amazonaws.com
    - ec2.amazonaws.com
    - ecs-tasks.amazonaws.com
```

## 📖 Usage Example

After deployment, use the role in your Lambda function or EC2 instance:

```python
import boto3

# The role will be automatically attached if using Lambda/EC2
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('MyAppTable')

# Put item
table.put_item(Item={'id': '123', 'data': 'example'})

# Get item
response = table.get_item(Key={'id': '123'})
```

## 🔒 Security Notes

- The role has full access (`dynamodb:*`) to the table. Consider restricting permissions for production use.
- Review the AssumeRolePolicyDocument to ensure only necessary services can assume the role.
- Enable encryption at rest by adding `SSESpecification` to the table properties.

## 📄 License

MIT License - feel free to use this template for your projects.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.