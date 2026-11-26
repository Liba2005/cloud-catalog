
# Enterprise Cloud Service Catalog

## Project Description

A Node.js and Express application that provides a cloud service catalog and system health APIs.

## Local Port vs Vercel Production Port

Locally, this application runs on my computer using port 8080 when no PORT environment variable is defined. The expression process.env.PORT || 8080 first checks whether an environment port has been supplied; if not, it selects 8080. I start the local server with npm start and open http://localhost:8080 in a browser. In production, Vercel hosts the Express application using its managed serverless runtime. Vercel handles incoming HTTP requests and deployment routing, rather than requiring me to expose a permanently running server on port 8080. The application reads the platform-provided PORT when available and exports the Express app for Vercel during deployment.

## API Endpoints

1. GET /api/services - Returns four cloud services.
2. GET /api/status - Returns system health information.

## Technologies Used

- Node.js
- Express.js
- HTML
- CSS
- GitHub
- Vercel
