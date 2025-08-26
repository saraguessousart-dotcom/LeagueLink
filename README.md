# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

![TaskOrbit Logo](./LeagueLink.png)
## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## LeagueLink

LeagueLink is a sports league organizer platform for managing local football, cricket, and basketball leagues. It leverages AWS serverless architecture for scalable, real-time, and secure management of teams, schedules, scores, standings, and media assets.

## Features
- **League Management:** Create and manage teams, schedules, scores, and standings.
- **Media Storage:** Upload and view match highlights, team logos, and documents.
- **Real-Time Scoreboard:** Standings and scores are updated in real-time using AWS CloudFront.
- **Authentication:** Secure login for players, coaches, and admins via AWS Cognito.
- **Automated Standings:** AWS Lambda updates league standings after games.
- **Notifications:** Match reminders and score alerts via AWS SNS.
- **Serverless Image Processing:** Users upload images to S3, triggering Lambda to process and resize images, storing results in another S3 bucket.

## AWS Architecture
### Core Services
- **Amazon S3:**
	- Stores original and processed images, match highlights, team logos, and documents.
- **AWS Lambda:**
	- Updates league standings after games.
	- Processes images (resize, watermark) on S3 upload events.
- **Amazon DynamoDB:**
	- Stores teams, schedules, scores, standings, and image metadata.
- **Amazon CloudFront:**
	- Delivers real-time scoreboard and standings to users globally.
- **Amazon Cognito:**
	- Manages authentication for players, coaches, and admins.
- **Amazon SNS:**
	- Sends match reminders and score alerts.
- **Amazon API Gateway (Optional):**
	- Exposes REST API endpoints for uploads and league management.
- **AWS Step Functions (Optional):**
	- Orchestrates complex workflows (e.g., multi-step image processing).

### Serverless Image Processing Flow
1. **User uploads image to S3 (original bucket).**
2. **S3 triggers Lambda function.**
3. **Lambda processes image (resize, watermark).**
4. **Processed image is stored in another S3 bucket.**
5. **DynamoDB stores metadata (filename, size, user, timestamp).**
6. **Optional: Step Functions orchestrate multi-step processing.**

### Security
- IAM roles restrict access to S3, Lambda, DynamoDB, and other resources.
- S3 bucket policies enforce secure uploads and downloads.
- Cognito ensures only authorized users access league management features.

### Deployment Steps
1. **Frontend:** Deploy React app to S3 and serve via CloudFront.
2. **Backend:** Deploy Lambda functions, DynamoDB tables, Cognito user pool, SNS topics, and S3 buckets using AWS CloudFormation or AWS CDK.
3. **Configure triggers:** S3 event triggers for Lambda, API Gateway endpoints, and Step Functions workflows.
4. **Set IAM roles and policies:** Secure access for all AWS resources.

## Learning Outcomes
- Build event-driven architectures with Lambda and S3 triggers.
- Understand cost-efficient, auto-scaling serverless applications.
- Enhance security using IAM roles and S3 bucket policies.

## Getting Started
1. Clone the repository.
2. Run `npm install` to install dependencies.
3. Run `npm run dev` to start the development server.
4. Follow the AWS deployment steps above to deploy the full solution.

---

*Replace placeholder AWS resources and configuration with your own before deploying to production.*
