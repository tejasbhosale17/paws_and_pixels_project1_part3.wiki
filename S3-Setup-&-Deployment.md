# Overview
AWS S3 allows you to host static websites (HTML, CSS, JavaScript, media files) with scalable storage. This guide walks through the steps to set up an S3 bucket, enable static website hosting, upload your website files, and make your site publicly accessible.

### Prerequisites

* AWS Account: Sign up [here](https://aws.amazon.com/).
* Website Files: Ensure you have HTML, CSS, JS, and media files for your site.
* AWS CLI (optional): For automation using the command line.

Steps to Deploy Website on AWS S3

1.Create an S3 Bucket
* Log in to AWS Console and navigate to S3.
* Click Create bucket.
* Choose a unique name for your bucket (e.g., my-website-bucket).
* Select a Region close to your users.
* Disable Block Public Access to allow public access.
* Click Create bucket.

2.Enable Static Website Hosting
* Open your bucket and go to the Properties tab.
* Scroll down to Static website hosting and click Edit.
* Select Enable and choose Host a static website.
* Set the Index document to index.html and optionally provide an Error document (e.g., error.html).
* Click Save changes.

3.Upload Your Website Files
* Go to the Objects tab in your bucket.
* Click Upload and drag your files (HTML, CSS, JS, media).
* Click Upload to finish.

4.Set Public Read Permissions
* Go to the Permissions tab of your bucket.
* Under Bucket Policy, paste the following policy (replace my-website with your bucket name): 
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Statement1",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::paws-pixels-project1-part3/*"
        }
    ]
}

5.Access Your Website
Once hosting is enabled, visit your website URL: http://paws-pixels-project1-part3.s3-website-us-east-1.amazonaws.com