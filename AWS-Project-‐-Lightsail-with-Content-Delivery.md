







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

# Connecting WordPress to Amazon Lightsail Bucket
Introduction
This guide walks you through the process of connecting a WordPress instance to an Amazon Lightsail bucket for efficient media offloading and content delivery.

Step 1: Complete the prerequisites
Complete the following prerequisites if you haven't already:
Create a WordPress instance in Lightsail. 
Create a bucket in the Lightsail object storage service. 
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/32a111c8-e169-4f80-870f-4bb18aa44d0c)

Step 2: Modify your bucket permissions

Sign in to the [Lightsail console](https://lightsail.aws.amazon.com/).
On the Lightsail home page, choose the Storage tab.
Choose the name of the bucket that you want to use with your WordPress website.
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/c2cde1fb-58e7-4fdf-a319-5124ef50470d)

Step 3: Attach the storage bucket to the wordpress instance

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/e08c9fbe-4272-44ba-bdbf-d5ac562fb264)

Step 5: Offload Media to S3
Enable the option to offload media to S3 in the plugin settings.
You can choose to offload existing media files to the bucket.

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/bf46b36d-6442-4da7-87fe-64f3cf1c915b)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/20e838e6-34c1-40f7-b114-2974a5a1ee76)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/c26ac96e-dd7c-4446-96e6-f5576579a1a6)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/0d901b06-b8a7-4242-8e25-a1c61ee1184b)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/0e07978c-1bf2-41b4-957b-ed519e52845e)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/a65f086b-4495-4c2b-8ecf-f19829208340)

Step 6: Test and Monitor
Upload new media files and verify they are offloaded to the Lightsail bucket.
Test your website to ensure content is loading from Lightsail storage bucket.

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/123b5a1e-b96f-4d40-ac18-33f89c772c33)

Observe that the file URL is with the Lightsail storage bucket
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/7be4a5d8-9224-4162-be39-1c8addb31605)

Verify on the Website that the image is loading from the Lightsail storgae bucket
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/66fbe3c4-d5c4-48d3-925a-277e70cf3ec1)


# Using an Amazon Lightsail bucket with a Lightsail content delivery network distribution

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/70b4b487-1c70-4016-a758-974ae0ee7f8a)

Contents

### ## Step 1: Complete the prerequisites
### ## Step 2: Modify your bucket permissions
### ## Step 3: Create a distribution with a bucket as the origin
### ## Step 4: Enable a custom subdomain for your distribution
### ## Step 5: Install the WP Offload Media Lite plugin on your WordPress website
### ## Step 6: Test the connection between your WordPress website and your Lightsail bucket and distribution


Ref: https://lightsail.aws.amazon.com/ls/docs/en_us/articles/amazon-lightsail-using-distributions-with-buckets

### ## Step 1: Complete the prerequisites
Create and configure a WordPress instance in Lightsail, and get the password to sign in to the administration dashboard.
Create a bucket in the Lightsail object storage service.

### ## Step 2: Modify your bucket permissions
Sign in to the [Lightsail console](https://lightsail.aws.amazon.com/).
On the Lightsail home page, choose the Storage tab.
Choose the name of the bucket that you want to use with your WordPress website.
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/c2cde1fb-58e7-4fdf-a319-5124ef50470d)

### ## Step 3: Create a distribution with a bucket as the origin
Choose Home on the top navigation menu of the Lightsail console.
On the Lightsail home page, choose the Networking tab.
Choose Create distribution.
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/dbeb7b38-8d08-4164-b85c-3f3f82924262)

Select the Ligthsail Bucket as Origin
![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/dc88db7a-db2c-4b38-83e7-9c76fc0fbc78)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/fb01b2d4-f604-4386-8e6c-4af3610cde60)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/dd963716-a2e3-47f4-9acf-43bb1b72aef9)

### ## Step 4: Enable a custom subdomain for your distribution

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/705403b8-1760-476a-b1f1-a88d8f61e439)

![image](https://github.com/prafulpatel16/aws-projects/assets/85041307/588f471e-3b87-458f-9552-c2f2149b729d)


Verify the images uploaded from Media are stored into Lightsail storage bucket







