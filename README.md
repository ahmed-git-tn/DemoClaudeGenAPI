# Ex1API - .NET Core Web API

A simple .NET 9.0 Web API with a sample WeatherForecast endpoint.

## Running Locally

```bash
dotnet run
```

The API will be available at `https://localhost:5001` or `http://localhost:5000`.

## API Endpoints

- `GET /weatherforecast` - Returns a 5-day weather forecast
- `GET /openapi/v1.json` - OpenAPI specification (Development only)

## Deploying to Render

### Prerequisites
1. A GitHub account
2. A Render account (sign up at https://render.com)

### Deployment Steps

1. **Push your code to GitHub:**
   ```bash
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

2. **Deploy on Render:**
   - Go to https://render.com and sign in
   - Click "New +" and select "Web Service"
   - Connect your GitHub repository
   - Configure the service:
     - **Name:** ex1api (or your preferred name)
     - **Environment:** Docker
     - **Region:** Choose the closest to you
     - **Branch:** main
     - **Plan:** Free
   - Click "Create Web Service"

3. **Wait for deployment:**
   - Render will automatically build and deploy your Docker container
   - Once complete, you'll get a URL like: `https://ex1api.onrender.com`

4. **Test your API:**
   - Visit: `https://YOUR_APP_NAME.onrender.com/weatherforecast`

### Important Notes

- Free tier services on Render spin down after 15 minutes of inactivity
- First request after inactivity may take 30-60 seconds to wake up
- HTTPS is automatically provided by Render

## Project Structure

- `Program.cs` - Main application entry point with minimal API configuration
- `Ex1API.csproj` - Project file
- `Dockerfile` - Docker configuration for deployment
- `appsettings.json` - Application configuration
- `appsettings.Production.json` - Production environment settings

## Technologies

- .NET 9.0
- ASP.NET Core Minimal APIs
- OpenAPI/Swagger
