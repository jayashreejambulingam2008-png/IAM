# IAM
# EXPERIMENT NO. 6
# Name : JAYASHREE J
# Register number: 212225040145
# Date : 08.12.2026

## Login into AWS and Implement Identity Management Using Amazon IAM

### Aim
To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.

### Requirements
- AWS Account
- Internet connection
- Web browser
- Amazon S3 bucket

### Procedure

**Step 1: Login to AWS Management Console**

1. Open a web browser.
2. Go to the AWS Management Console.
3. Sign in using the AWS account credentials.
4. Search for IAM using the AWS search bar.
5. Open IAM (Identity and Access Management).

**Step 2: Create an IAM Group**

1. In the IAM dashboard, select User groups from the left-side menu.
2. Click Create group.
3. Enter the group name: `cloudSecurity_2026`.
4. Do not add users at this stage if the user will be created separately.
5. Click Create user group.

<img width="556" height="243" alt="Screenshot 2026-12-08 085214" src="https://github.com/user-attachments/assets/3cfe23aa-22f3-4af7-a8d2-f62613604942" />


The group `cloudSecurity_2026` is now created.

**Step 3: Attach an IAM Policy to the Group**

1. Open the `cloudSecurity_2026` group.
2. Select the Permissions tab.
3. Click Add permissions.
4. Select Attach policies directly.
5. Search for `AmazonS3ReadOnlyAccess`.
6. Select the checkbox for AmazonS3ReadOnlyAccess.
7. Click Next and then Add permissions.

The group now has read-only access to Amazon S3.

<img width="557" height="265" alt="Screenshot 2026-12-08 085330" src="https://github.com/user-attachments/assets/752f6a6a-6809-4c44-a838-4511c330b7d7" />
<img width="524" height="245" alt="Screenshot 2026-12-08 085404" src="https://github.com/user-attachments/assets/d4bc7131-ecf3-4118-8a34-5f17016f720f" />


**Step 4: Create an IAM User**

1. From the IAM navigation menu, select Users.
2. Click Create user.
3. Enter the username: `student01`.
4. Click Next.

<img width="547" height="258" alt="Screenshot 2026-12-08 085430" src="https://github.com/user-attachments/assets/2b82cdd5-6be4-4d06-813a-5794a2572615" />



**Step 5: Add the User to the IAM Group**

1. On the Permissions page, select Add user to group.
2. Select `cloudSecurity_2026`.
3. Click Next.
4. Review the configuration.
5. Click Create user.

The user is now a member of the `cloudSecurity_2026` group.

**Step 6: Verify User Permissions**

1. Open IAM → Users.
2. Click `student01`.
3. Open the Permissions tab.
4. Verify that the following policy is displayed: `AmazonS3ReadOnlyAccess`.
5. Check the Attached via column.
6. It should indicate that the policy is attached through Group: `cloudSecurity_2026`.

This demonstrates the following permission hierarchy:

```text
student01
     |
     v
cloudSecurity_2026
     |
     v
AmazonS3ReadOnlyAccess
     |
     v
Amazon S3 Read-only Access
```
<img width="542" height="254" alt="Screenshot 2026-12-08 085510" src="https://github.com/user-attachments/assets/87bafd64-7973-4287-9b06-169e82fbe52f" />



**Step 7: Enable Console Access**

Initially, console access for `student01` may be disabled.

1. Open IAM → Users → student01.
2. Select Security credentials.
3. Locate Console access / AWS Management Console access.
4. Enable console access.
5. Create a console password for `student01`.
6. Complete the configuration.


**Step 8: Obtain the AWS Account ID**

The IAM user login requires the AWS account ID.

1. Your AWS account ID is a 12-digit number.
2. It can be found in the AWS account information.
   

<img width="542" height="254" alt="Screenshot 2026-12-08 085510" src="https://github.com/user-attachments/assets/2e09bb2b-aba8-411b-b358-762688d0174d" />



**Step 9: Login as the IAM User**

1. Sign out from the current AWS administrator/root session.
2. Open a new browser window or Incognito/Private window.
3. Open the AWS sign-in page.
4. Select IAM user login.
5. Enter the AWS account ID.
6. Enter the IAM username: `student01`.
7. Enter the password created in Step 7.
8. Click Sign in.




**Step 10: Verify Amazon S3 Access**

1. After logging in as `student01`, search for S3.
2. Open Amazon S3.
3. Select General purpose buckets.
4. Verify that the previously created S3 bucket is visible.
5. Open the bucket.
6. Verify that the user can view the bucket and its objects.

This confirms that the IAM policy is providing S3 read access.

<img width="545" height="245" alt="Screenshot 2026-12-08 085532" src="https://github.com/user-attachments/assets/69b7860d-0486-4f58-b2b0-22113ecc9b78" />



**Step 11: Verify Least-Privilege Access**

The user `student01` has been assigned:

`AmazonS3ReadOnlyAccess`

Therefore, the user should have read access but should not have permission to perform S3 write/delete operations.

For testing:

1. Open the S3 bucket as `student01`.
2. Observe the available operations.
3. Do not delete any existing object.
4. If you test an upload operation, do not use an important file.
5. The actual permission check occurs when AWS attempts the S3 operation.
6. A read-only user should receive an Access Denied response for unauthorized write/delete operations.

<img width="521" height="217" alt="Screenshot 2026-12-08 085948" src="https://github.com/user-attachments/assets/8a2b8aca-f899-43df-9106-56fd11821f9b" />


### Result

Thus, Identity and Access Management (IAM) was successfully implemented in AWS by creating an IAM group, assigning an S3 read-only policy, creating an IAM user, enabling console access, and verifying permission-based access to Amazon S3.
