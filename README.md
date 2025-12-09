# AWS Amplify Image Editing Tool

A web-based image editing application built with AWS services including Cognito for authentication and API Gateway for backend operations.

## Features

- User authentication with AWS Cognito
- Image editing capabilities
- Serverless backend with AWS API Gateway
- Secure content delivery

## Prerequisites

- AWS Account
- AWS Cognito User Pool
- AWS API Gateway endpoint
- Node.js (for local development)

## Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd AWS-Amplify-Code
```

2. Configure AWS resources:
   - Copy `config/config.example.js` to `config/config.js`
   - Update the values in `config/config.js` with your AWS resource identifiers:
     - Cognito User Pool ID
     - Cognito App Client ID
     - AWS Region
     - API Gateway URL

3. Deploy the `dist` folder to AWS Amplify or any static hosting service

## Configuration

See [config/README.md](config/README.md) for detailed configuration instructions.

## Deployment

### AWS Amplify
1. Push your code to GitHub
2. Connect your repository to AWS Amplify
3. Amplify will automatically build and deploy your application

### Manual Deployment
Upload the entire project to your hosting service, ensuring the `config/config.js` file is properly configured.

## Security

- Never commit `config/config.js` with real credentials to version control
- Use the provided `config.example.js` as a template
- Configure Content Security Policy as needed for your environment

## License

MIT
