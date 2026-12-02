 # CREATE AN  ACCOUNT IN AWS SET UP A ROOT USER AND AN IAM USER 
 ## NAME: THASLIMA BANU V
 ## REG NO : 26018475
  ## AIM
       To Create an Account in AWS Set up a Root user and an IAM user.
## PROBLEM STATEMENT
    Explain about the Experiment.

## ALGORITHM
 ### Steps 1:Sign Up for an AWS Account (Root User Creation)
Go to the AWS Management Console homepage and click Create an AWS Account.

Enter your Root user email address and choose an AWS account name.

Click Verify email address, check your inbox for the verification code, and enter it to proceed.

Create and confirm a strong password for your root user.
 ### Steps 2:Provide Contact and Billing Information
Select your account type (Personal or Professional) and fill in your contact details (name, phone number, address, country).

Read and accept the AWS Customer Agreement, then click Continue.

Enter your valid credit or debit card details for identity verification and billing. (AWS has a Free Tier, but a small temporary authorization charge may apply to verify the card).

Complete the phone verification step (SMS or voice call) to confirm your identity and activate your account. Choose the Basic Support (Free) plan when prompted.
 ### Steps 3:Secure Your Root User with MFA
Log in to the AWS Management Console as the Root user.

Click on your account name in the top-right corner and select Security credentials.

Scroll down to the Multi-factor authentication (MFA) section and click Assign MFA device.

Choose an authenticator app (such as Google Authenticator, Authy, or a hardware token), scan the QR code, and enter two consecutive sequential MFA codes to complete activation. Note: Never use the root user for daily operational tasks; use it only for initial setup and billing.
 ### Steps 4:Navigate to the IAM Dashboard
In the top search bar of the AWS Console, type IAM and select IAM (Identity and Access Management) from the services list.

Look at the left-hand navigation pane to manage access, users, and security tools.
 ### Steps 5:Create an IAM User for Daily Use
In the IAM dashboard, click on Users in the left menu, then click Create user.

Enter a User name (e.g., admin-user or your name) and check the box for Provide user access to the AWS Management Console if you need console access.

Select I want to create an IAM user, choose a custom password, and uncheck the password reset requirement if preferred. Click Next.

Set permissions by choosing Attach policies directly, search for and select AdministratorAccess (or another specific policy depending on your needs), and click Next.

Review your settings and click Create user. Save the console sign-in URL and credentials securely.

## OUTPUT


<img width="1916" height="108<img width="1910" height="792" alt="Screenshot 2026-10-23 134332" src="https://github.com/user-attachments/assets/bc27f234-1efa-4ffb-bd10-0c54e344c0a6" />
<img width="722" height="462" alt="Screenshot 2026-10-26 154612" src="https://github.com/user-attachments/assets/133b28aa-edef-489c-8b61-6a9c17204d05" />
<img width="1913" height="847" alt="Screenshot 2026-10-26 154627" src="https://github.com/user-attachments/assets/8f78c829-8d7c-44b4-8367-6bceb71fefe0" />
<img width="1913" height="847" alt="Screenshot 2026-10-26 154627" src="https://github.com/user-attachments/assets/343ad30d-87ca-4641-8a96-1caa77835ce9" />






## RESULT
The AWS account was successfully created, with set up for the root user . Additionally, an IAM user was created with specified permissions, allowing for secure, controlled access to AWS resources without the use of the root account.
 

  


