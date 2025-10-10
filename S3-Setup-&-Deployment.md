# Overview
AWS S3 allows you to host static websites (HTML, CSS, JavaScript, media files) with scalable storage. This guide walks through the steps to set up an S3 bucket, enable static website hosting, upload your website files, and make your site publicly accessible.

### Prerequisites

* AWS Account: Sign up [here](https://aws.amazon.com/).
* Website Files: Ensure you have HTML, CSS, JS, and media files for your site.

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
* Why this policy?
  * s3:GetObject → Allows users to read or download website files.
  * "Principal": "*" → Makes files publicly accessible to all users.
  * "/*" → Ensures the policy applies to all objects inside the bucket.

5.Access Your Website
Once hosting is enabled, visit your website URL: http://paws-pixels-project1-part3.s3-website-us-east-1.amazonaws.com

## Cost Analysis
* Total Website Size: ~10 MB (0.01 GB).
     Storage Cost: $0.023 per GB/month → 0.01 GB × $0.023 = $0.00023/month (less than a cent).
* Data Transfer Out:
     AWS provides 100 GB/month free of data transfer to the internet.
     A 10 MB site can serve roughly 10,000 visits before exceeding the free limit.
* Requests:
     GET/PUT requests cost only fractions of a cent per 1,000 requests.
* Estimated Monthly Cost:
     ~$0.00–$0.05/month for light to moderate traffic.


## Deployment Screenshots
<img width="1268" height="693" alt="ss bucket" src="https://github.com/user-attachments/assets/dd573e16-e787-4cd2-93f1-93a9cf543362" />


<img width="1616" height="720" alt="object contents" src="https://github.com/user-attachments/assets/5b18fd1b-78b2-4c1e-ab6b-ba2af748cfc9" />


<img width="1574" height="747" alt="enable static website setting" src="https://github.com/user-attachments/assets/6b9a125b-6c9a-4c62-b4b6-36525d355907" />


<img width="1339" height="770" alt="permissions ss" src="https://github.com/user-attachments/assets/8d3d4e9e-d62b-4b8f-b914-a711f677b58b" />


<img width="1635" height="852" alt="signin page ss" src="https://github.com/user-attachments/assets/6c8ae62d-4f3e-47b9-9449-e0759740e01a" />


<img width="1579" height="956" alt="home page ss" src="https://github.com/user-attachments/assets/779fe06f-a499-42eb-b292-ebc7af4aa895" />


<img width="1621" height="958" alt="about page ss" src="https://github.com/user-attachments/assets/4e0cd558-ea7c-4654-b938-3d3165030161" />


<img width="1624" height="984" alt="contact page ss" src="https://github.com/user-attachments/assets/93b84fc5-6316-4e4a-9e60-a5e0e49eea35" />
