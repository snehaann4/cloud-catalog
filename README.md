# cloud-catalog

## Enterprise Cloud Service Catalog

When running the Cloud Service Catalog locally, the Express application uses port 8080 by default. The developer accesses the application through http://localhost:8080 because the local computer hosts the server. The port is specified in the application code. In production, Vercel hosts the application on its cloud platform and provides a port through the PORT environment variable. The application must use this assigned port instead of assuming port 8080. Our code uses process.env.PORT || 8080. This means Vercel uses its assigned port, while local development falls back to port 8080.This allows the application to work in both environments consistently and reliably.