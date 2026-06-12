#  Bedrock Agent — Bank Account Status Checker

An **Amazon Bedrock Agent** powered by **Amazon Nova Pro** that lets users query their bank account opening status in natural language. The agent uses an **Action Group** backed by an **OpenAPI schema**, **AWS Lambda**, and **DynamoDB** to retrieve live account data.

---

##  Architecture


<p align="center">
  <img src="Architecture.png" width="800">
</p>

```
User
 │
 ▼
Amazon Bedrock Agent (Nova Pro)
 │  ← Preprocessing: extracts AccountID from natural language
 │
 ▼
Action Group
 ├── OpenAPI Schema (stored in S3)         ← tells agent what API exists
 └── Lambda: newBankAccountStatus          ← invoked by agent
      │
      ▼
   DynamoDB: Customer_Account_Status       ← fetches account record
```

**Flow:**
1. User asks: *"What is the status of AccountID = 7777?"*
2. Bedrock Agent preprocesses the prompt and identifies the required API call
3. Agent matches the intent to the OpenAPI schema (`/newBankAccountStatus`)
4. Lambda is invoked with `AccountID` as a parameter
5. Lambda queries DynamoDB and returns account status + reason
6. Agent formulates a natural language response back to the user

---

##  AWS Services Used

| Service | Role |
|---|---|
| Amazon Bedrock Agent | Orchestration + NLU |
| Amazon Nova Pro | Foundation model |
| S3 | Stores OpenAPI schema |
| AWS Lambda | Action Group executor |
| Amazon DynamoDB | Account status data store |

---


##  How to Deploy — Step by Step (AWS Console)

### Prerequisites
- AWS account with access to Amazon Bedrock
- Amazon Nova Pro enabled under **Bedrock → Model Access**

---

### Step 1 — Create DynamoDB Table

1. Go to **AWS Console → DynamoDB → Tables → Create table**
2. Table name: `Customer_Account_Status`
3. Partition key: `AccountID` → type **Number**
4. Leave everything else default → click **Create table**

**Seed sample data:**

1. Open the table → click **Explore table items → Create item**
2. Switch to **JSON view** and paste:

```json
{
  "AccountID": {"N": "7777"},
  "AccountName": {"S": "Ishwar Raj"},
  "Status": {"S": "Pending"},
  "Reason": {"S": "InvalidAddressProof"}
}
```

3. Click **Create item**

---

### Step 2 — Create Lambda Execution Role

1. Go to **IAM → Roles → Create role**
2. Trusted entity: **AWS service** → **Lambda** → Next
3. Attach policies:
   - `AWSLambdaBasicExecutionRole`
   - Create an **inline policy** with this JSON:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "dynamodb:GetItem",
      "Resource": "arn:aws:dynamodb:*:*:table/Customer_Account_Status"
    }
  ]
}
```
4. Role name: `LambdaBedrockBankRole` → **Create role**

---

### Step 3 — Deploy Lambda Function

1. Go to **Lambda → Functions → Create function**
2. Author from scratch
   - Function name: `newBankAccountStatus`
   - Runtime: **Python 3.12**
   - Execution role: **Use existing role** → `LambdaBedrockBankRole`
3. Click **Create function**
4. In the **Code** tab, replace the default code with the contents of `agentpythonlambda.py`
5. Click **Deploy**

**Add Bedrock resource-based permission:**

1. In the Lambda function → **Configuration → Permissions**
2. Scroll to **Resource-based policy statements → Add permissions**
3. Select **AWS service**
   - Service: `bedrock.amazonaws.com`
   - Statement ID: `bedrock-invoke`
   - Principal: `bedrock.amazonaws.com`
   - Action: `lambda:InvokeFunction`
4. Click **Save**

---

### Step 4 — Upload OpenAPI Schema to S3

1. Go to **S3 → Create bucket**
   - Bucket name: `bedrock-agent-bank-schema-<your-suffix>` (must be globally unique)
   - Region: same as your Lambda
   - Block all public access: **ON** (default)
2. Open the bucket → **Upload → Add files**
3. Upload `BankstatusOpenAPI.yaml`
4. Click **Upload**

---

### Step 5 — Enable Nova Pro Model Access

1. Go to **Amazon Bedrock → Model Access**
2. Find **Amazon Nova Pro** → click **Manage model access**
3. Check **Amazon Nova Pro** → **Save changes**
4. Wait for status to show **Access granted** (usually instant)

---

### Step 6 — Create Bedrock Agent

1. Go to **Amazon Bedrock → Agents → Create Agent**
2. Agent name: `BankAccountStatusAgent`
3. Model: **Amazon Nova Pro**
4. Agent Instructions (paste exactly):
```
You are a retail banking assistant. When a user asks about their account status,
extract the AccountID and call the newBankAccountStatus API to retrieve
the current status and reason. Explain the reason in plain English.
```
5. Click **Save**

---

### Step 7 — Add Action Group

1. In the agent page → **Action Groups → Add**
2. Action group name: `BankAccountActionGroup`
3. Action group type: **Define with API schemas**
4. Lambda function: select `newBankAccountStatus`
5. API Schema: **Select from S3** → browse to your uploaded `BankstatusOpenAPI.yaml`
6. Click **Save**

Bedrock will automatically add the resource-based permission to Lambda if not already present — confirm the dialog if prompted.

---

### Step 8 — Prepare and Test Agent

1. Click **Prepare** (top right of agent page) — wait for status: **Prepared**
2. Open the **Test** panel on the right side
3. Try these prompts:

```
What is the status of AccountID = 7777?
```
```
What does InvalidAddressProof mean?
```

Expected response: Agent calls the Action Group, Lambda queries DynamoDB, and returns the status with a plain English explanation of the reason.

---

##  Lambda Code Explained

`lambda/agentpythonlambda.py`

- Extracts `AccountID` from `event["parameters"][0]["value"]`
- Queries DynamoDB `Customer_Account_Status` table using `get_item`
- Returns response in Bedrock Action Group format (`actionGroup`, `apiPath`, `httpMethod`, `httpStatusCode`)
- Passes through `sessionAttributes` and `promptSessionAttributes` for multi-turn conversations

---

##  OpenAPI Schema Explained

`schema/BankstatusOpenAPI.yaml`

- Defines the `/newBankAccountStatus` GET endpoint
- The `description` field is critical — Bedrock semantically matches user intent to this field to decide which API to call
- Returns `AccountName`, `AccountID`, `Status`, and `Reason` fields

---

