

## **IAM - Identity and Access Management**

IAM is AWS service that controls who can access your account and can do what. Handles two things:
  - **Authentication**: who are you?
  - **Authorization**: what are you allowed to do?

There is a root account that is created by default, and user account that we create along with Groups. Groups can only contain users and not other groups.

A Singular Users can be included in multiple groups.
We create groups and assign permissions to groups rather than to individual users then we add users to the specific groups according to the permissions required.

Components:
- Root user: identity created with account, with full permissions
- IAM Users: created individually for a person
- IAM Group: Collection of users that share permissions
- IAM Policy: A Json document that allows or denies actions


IAM Policies are applied to Groups and we add users to groups that we want to apply permissions collectively

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```
Policies defines user permissions. Follow principle of least privilege - don't give more permissions than a user needs




