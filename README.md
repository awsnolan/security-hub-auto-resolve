# Security Hub Auto-Resolve Deleted Resource Findings

Automatically resolves AWS Security Hub findings for resources that have been deleted or terminated. This prevents orphaned findings from cluttering your security posture view and reduces alert fatigue for security teams.

## Source

This solution is based on the AWS Security Blog post:
[Automatically resolve Security Hub findings for resources that no longer exist](https://aws.amazon.com/blogs/security/automatically-resolve-security-hub-findings-for-resources-that-no-longer-exist/) (January 2022, by Kris Normand, Cory Smith, Kafayat Adeyemi, and Justin Kontny).

The templates in this repository have been updated from the original blog code with the following improvements:
- Python runtime upgraded from 3.8 (EOL) to 3.12
- ARM64 (Graviton) architecture for cost optimisation
- Fixed a bug where findings from one resource could bleed into subsequent iterations
- Bare `except` replaced with explicit `ClientError` handling and logging
- Dead letter queues and retry policies for resilience
- EventBridge rule filters out failed API calls to avoid unnecessary invocations
- Parameterised function names and stack-level outputs
- Log group with retention policy to control costs
- Consistent YAML style and shorthand intrinsic functions

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│  Linked Account (Member)                                            │
│                                                                     │
│  User deletes resource → CloudTrail → EventBridge Rule              │
│                                           │                         │
│                                           ▼                         │
│                              Forward to Admin Event Bus              │
└─────────────────────────────────────────────────────────────────────┘
                                            │
                                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Security Hub Admin Account                                         │
│                                                                     │
│  Default Event Bus → EventBridge Rule → Lambda                      │
│                                           │                         │
│                                           ▼                         │
│                              GetFindings → BatchUpdateFindings       │
│                              (Set workflow status to RESOLVED)       │
│                                           │                         │
│                                           ▼                         │
│                              Resolution propagates to members        │
└─────────────────────────────────────────────────────────────────────┘
```

## Supported Resources

| Resource Type | Trigger Event |
|---------------|---------------|
| EC2 Instances | `TerminateInstances` |
| IAM Roles | `DeleteRole` |
| S3 Buckets | `DeleteBucket` |

You can extend support to other resource types (security groups, RDS instances, IAM users, etc.) by updating the EventBridge event pattern and the Lambda function's ARN mapping logic.

## Prerequisites

- AWS Security Hub enabled and configured with a [delegated administrator account](https://docs.aws.amazon.com/securityhub/latest/userguide/designate-orgs-admin-account.html)
- AWS Config enabled in all member accounts
- AWS CloudTrail logging enabled
- AWS Organizations configured

## Deployment

### Step 1: Configure the Event Bus Policy (Admin Account)

Before deploying the stacks, add a resource policy to the **default event bus** in the Security Hub admin account. This allows member accounts to forward events.

Replace `<Region>`, `<AdminAccountID>`, and `<OrgID>` with your values:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOrgAccountsPutEvents",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "events:PutEvents",
      "Resource": "arn:aws:events:<Region>:<AdminAccountID>:event-bus/default",
      "Condition": {
        "StringEquals": {
          "aws:PrincipalOrgID": "<OrgID>"
        }
      }
    }
  ]
}
```

Apply using the AWS CLI:

```bash
aws events put-permission \
  --event-bus-name default \
  --policy file://event-bus-policy.json
```

### Step 2: Deploy Admin Account Stack

Deploy `sechubautoresolve.yml` in the Security Hub administrator account:

```bash
aws cloudformation deploy \
  --template-file sechubautoresolve.yml \
  --stack-name security-hub-auto-resolve \
  --capabilities CAPABILITY_IAM \
  --region <Region>
```

### Step 3: Deploy Linked Account Stack

Deploy `linkedaccounttemplate.yml` in each Security Hub member account. You'll need to provide the admin account ID:

```bash
aws cloudformation deploy \
  --template-file linkedaccounttemplate.yml \
  --stack-name security-hub-event-forwarder \
  --parameter-overrides SecurityHubAdminAccountId=<AdminAccountID> \
  --capabilities CAPABILITY_IAM \
  --region <Region>
```

**Tip:** Use [CloudFormation StackSets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/what-is-cfnstacksets.html) to deploy across all member accounts in your organization:

```bash
aws cloudformation create-stack-set \
  --stack-set-name security-hub-event-forwarder \
  --template-body file://linkedaccounttemplate.yml \
  --parameters ParameterKey=SecurityHubAdminAccountId,ParameterValue=<AdminAccountID> \
  --capabilities CAPABILITY_IAM \
  --permission-model SERVICE_MANAGED \
  --auto-deployment Enabled=true,RetainStacksOnAccountRemoval=false
```

> **Note:** StackSets does not deploy to the StackSet administrator account by default. Deploy the admin stack separately.

## Monitoring

### Verify findings are being resolved

In the Security Hub console:
1. Navigate to **Findings**
2. Filter by: `Workflow status = RESOLVED` and `Note updated by = DeletedResourceFindingResolver`
3. Optionally group by `ProductName` and save as a custom insight

### Monitor for failures

Check the dead letter queues for failed events:
- Admin account: `security-hub-auto-resolve-deleted-resource-findings-dlq`
- Linked accounts: `sechub-event-forward-dlq-<AccountID>`

Consider adding a CloudWatch alarm on `ApproximateNumberOfMessagesVisible > 0` for early detection of failures.

## Files

| File | Deploy To | Purpose |
|------|-----------|---------|
| `sechubautoresolve.yml` | Security Hub admin account | EventBridge rule + Lambda to resolve findings |
| `linkedaccounttemplate.yml` | Each member account | EventBridge rule to forward delete events to admin |

## License

This solution is derived from AWS sample code published on the AWS Security Blog. See the original blog post for AWS's terms of use for sample code.
