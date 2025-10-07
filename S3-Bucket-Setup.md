# # S3 Bucket Setup

#####  1) Bucket & Region
Bucket Name: paws-and-pixels-project1-part3-web 
region: US East (N. Virginia) us-east-1
<img width="1603" height="761" alt="properties page" src="https://github.com/user-attachments/assets/fe930313-9237-41b0-bcec-31c3d14dc122" />

##### 2) Uploaded Objects
<img width="1616" height="720" alt="object contents" src="https://github.com/user-attachments/assets/2695c2ab-c6bf-4c0e-960d-11f0ef8caa21" />


#####  3) Static Website Hosting
- Index document: `index.html`
<img width="1574" height="747" alt="enable static website setting" src="https://github.com/user-attachments/assets/24a59577-833f-43fe-822b-92f48078476b" />


#####  4) Bucket Policy (public read for website)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Statement1",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::paws-and-pixels-project1-part3-web/*"
    }
  ]
}
```

#####  5) Live site running (URL visible)
 http://paws-and-pixels-project1-part3-web.s3-website-us-east-1.amazonaws.com/