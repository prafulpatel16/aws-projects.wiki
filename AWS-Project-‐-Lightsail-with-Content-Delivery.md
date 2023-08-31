







Create wordpress instance
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/bccaec69-ade4-494b-b301-e4637a268254)

Create Static ip
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/66c0545a-b5aa-4109-a4db-48055e0444fd)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/f2534436-61c0-4656-a9a9-57f3056873e3)

Access wordpress Blog from Browser using static ip
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/f18ff8bc-227d-4ac2-99a4-3b496d90f637)

SSH into wordpress from terminal
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/bfc95ca1-e42d-4b30-8c92-a1c082ace138)

After the browser-based SSH client window opens, enter the following command to retrieve the default application password:

cat $HOME/bitnami_application_password
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/008903ca-abd2-4fe9-85c4-8f7dd369e537)

Access wordpress admin panel
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/4c510f0a-0ddc-489a-8bbb-acb27709ec36)

username: user
password: cat from terminal

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/8ab2d8a5-8192-48ab-afeb-0918b2963456)

Assign custom domain
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/268921e8-c88d-494b-8349-5e96b5b1becc)

View DNS Records
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/379c6dbf-abb0-4ded-9937-cd3cab06ebca)


Upload some video and image files to blog and view on browser
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/1d8baeb6-0b64-4a7e-8571-079a664d7a11)


Pre Requisite:

1. wordrepss instance must be laucnhed
2.Static ip assigned to the instance
3.Media bucket must be created

Create Distribution
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/65b7ae7b-441c-44ce-ab04-7994a918f2b5)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/4b7b4ae0-9558-457f-b476-e9764b282868)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/6d06eed3-448f-42ba-9a9e-fcd78ba35a9d)

## Choose Wordpress as Origin
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/d35f705f-c03f-42ac-90a5-aa8f91af4aee)


Create Certificate
Attach Certificate
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/8d48a332-bc4b-48db-bee3-a3633c0df9d9)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/14424881-a9b8-49a4-aec8-41b674038275)


Wordrepss web with media and image file
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/3437afef-7ab9-4ecc-b3c0-ce2d0d116104)


Static images and media hits from cloudfront
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/38921d9d-1cbb-4902-a0a1-b05abddcfd7a)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/b6dd6c43-36fe-40c9-bc1f-fc31e1f1762c)

media file
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/79f9e80c-f6e8-49e1-8b8c-9cd2827f6fb0)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/9a2a1606-2497-43c9-b09f-45c1410bd4ce)


-------------------------------------------

Connecting WordPress to Amazon Lightsail Bucket
In this guide, we'll walk you through the process of connecting a WordPress instance to an Amazon Lightsail bucket to offload media files and static content.

Step 1: Create an S3 Bucket
Log in to your AWS Management Console.
Navigate to the S3 service.
Click "Create bucket" and provide a unique bucket name.
Configure bucket permissions to restrict public access and enable CORS.
Step 2: Install and Configure WordPress
Set up a WordPress instance on Amazon Lightsail.
Access your WordPress admin dashboard.
Step 3: Install the AWS S3 and CloudFront Plugin
Install the "Amazon S3 and CloudFront" plugin from the WordPress plugin repository.
Activate the plugin and navigate to its settings.
Step 4: Configure the Plugin
In the plugin settings, enter your AWS access key, secret key, and the S3 bucket name you created earlier.
Choose your desired region for the bucket.
Configure optional settings such as CloudFront integration.
Step 5: Offload Media to S3
Enable the option to offload media to S3 in the plugin settings.
You can choose to offload existing media files to the bucket.
Step 6: Update URLs
Use a search and replace plugin to update URLs in your posts and pages.
Replace the URLs pointing to "wp-content/uploads" with the S3 bucket URL.
Step 7: Secure Access
Configure S3 bucket policies and IAM roles to control access to the media files.
Ensure that only authorized users and services have access.
Step 8: Update Lightsail Security Group
Modify the Lightsail instance's security group to allow outbound traffic to S3 bucket endpoints.
Step 9: Test and Monitor
Upload new media files and verify they are offloaded to the S3 bucket.
Test your website to ensure content is loading from S3.
Monitor performance to confirm improvements.
Step 10: (Optional) Set Up CloudFront
If desired, set up an Amazon CloudFront distribution for further content delivery optimization.
Configure CloudFront to use the S3 bucket as the origin.
















