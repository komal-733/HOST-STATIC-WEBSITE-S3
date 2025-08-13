# Amazon S3 Static Website Hosting: Project Summary
# Project Overview
This project guides you through creating and hosting a fully static website on Amazon S3 without any servers. You configure bucket settings for public access, upload your HTML, CSS, and JavaScript files, and secure your content with ACLs, bucket policies, and presigned URLs. Finally, you enable versioning to protect and recover past versions of your website files.

# Steps
# 1. Create an S3 Bucket
- Open the AWS Management Console and navigate to Amazon S3.
- Choose Create bucket, enter a globally unique name (e.g., sim-website), and enable ACLs.
- Disable “Block all public access” and acknowledge the risk.
- Enable bucket versioning and add a tag (Department: Marketing).
- Create the bucket.
# 2. Configure Static Website Hosting
- Select your new bucket and go to the Properties tab.
- Scroll to Static website hosting, click Edit, and enable hosting.
- Set Index document to index.html and Error document to error.html.
- Save changes and note the bucket website endpoint (initially returns 403).
# 3. Upload Website Content
- Switch to the Objects tab and click Upload.
- Add index.html, script.js, and style.css from your local folder.
- Start and confirm the upload.
# 4. Enable Public Access to Objects
- Refresh the website endpoint tab to see the 403 Forbidden message.
- In the S3 console, select all three objects and choose Make public using ACL.
- Refresh the website endpoint to view your static site.
# 5. Share Objects with a Presigned URL
- Upload a new private object (e.g., new-report.png).
- Select it, choose Share with a presigned URL, and set expiration to 2 minutes.
- Copy and open the URL in a new tab to verify access, then refresh after expiration to confirm denial.
# 6. Secure the Bucket with a Policy
- Go to the Permissions tab and edit the Bucket policy.
- Paste a JSON policy denying s3:DeleteObject on your key website files.
- Attempt to delete index.html to confirm deletion is blocked.
# 7. Update the Website Content
- Download and open index.html in Notepad, change “Served from Amazon S3” to “Created by Jane,” and save.
- Re-upload the updated index.html and make it public.
- Visit the object URL to verify the content update.
# 8. Explore File Versions
- In the Objects tab, click Show versions.
- Observe version IDs for each file and two versions of index.html.
- Understand that versioning allows you to restore or compare past object versions.

