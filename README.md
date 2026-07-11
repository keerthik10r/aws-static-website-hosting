# AWS Static Website Hosting

## Intern ID
`<PASTE YOUR CODTECH INTERN ID HERE>`

## Project Overview
This project demonstrates hosting a static website (HTML + CSS) using **Amazon S3 (Simple Storage Service)**. S3's static website hosting feature allows S3 buckets to serve web content directly over HTTP without needing a traditional web server (like Apache or Nginx).

## What is S3 Static Website Hosting?
Amazon S3 is primarily an object storage service, but it also supports serving static files (HTML, CSS, JS, images) as a website. This is a common, low-cost way to host:
- Portfolio websites
- Landing pages
- Documentation sites
- Single Page Applications (SPAs)

Since there's no server to manage, it's cheap, scalable, and highly available by default.

## Project Files
| File | Purpose |
|---|---|
| `index.html` | Main webpage content |
| `style.css` | Styling for the webpage |
| `bucket-policy.json` | IAM policy allowing public read access to bucket objects |
| `README.md` | This documentation |

## Architecture

```
   Visitor Browser
         |
         | HTTP GET request
         v
  S3 Bucket Website Endpoint
  (bucket-name.s3-website-region.amazonaws.com)
         |
         v
   index.html + style.css
   served as static content
```

## Deployment Steps (AWS Console)

1. **Create an S3 Bucket**
   - Go to AWS S3 Console → "Create bucket"
   - Choose a globally unique bucket name (e.g., `keerthik-portfolio-2026`)
   - Uncheck "Block all public access" (required for public website hosting)
   - Acknowledge the public access warning

2. **Upload Website Files**
   - Upload `index.html` and `style.css` to the bucket root

3. **Enable Static Website Hosting**
   - Go to bucket → Properties tab → "Static website hosting" → Edit
   - Enable it, set:
     - Index document: `index.html`
     - Error document: `index.html` (or a custom 404 page)
   - Save changes — AWS will generate a website endpoint URL

4. **Attach Bucket Policy**
   - Go to bucket → Permissions tab → Bucket Policy
   - Paste the contents of `bucket-policy.json` (replace `YOUR-BUCKET-NAME` with your actual bucket name)
   - Save

5. **Access the Website**
   - Use the endpoint URL shown under Properties → Static website hosting
   - Format: `http://<bucket-name>.s3-website-<region>.amazonaws.com`

## Key AWS Concepts Demonstrated
- **Object Storage** — storing files as objects in S3
- **IAM Bucket Policies** — JSON-based access control
- **Static Website Hosting** — serving content without a backend server
- **Public Access Configuration** — controlled exposure of resources to the internet

## Cost
S3 static hosting is extremely low-cost for small sites and falls within the **AWS Free Tier**:
- 5 GB storage free
- 20,000 GET requests/month free
- 2,000 PUT requests/month free

## Notes
This project was built as part of a cloud computing internship to demonstrate practical understanding of AWS S3 static website hosting, IAM bucket policies, and static web deployment concepts.
