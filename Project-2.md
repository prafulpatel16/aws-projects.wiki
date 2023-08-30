Configure Amazon S3 Bucket Permissions:

In your S3 bucket, set the bucket policy to deny public access to the bucket. This will ensure that the videos are only accessible through CloudFront.
Configure CloudFront Behavior:

In your CloudFront distribution settings, go to the "Behaviors" tab.
Edit the default behavior.
Under "Viewer Protocol Policy," select "Redirect HTTP to HTTPS."
Under "Allowed HTTP Methods," select "GET, HEAD."
Configure other settings as needed and save the behavior.