# Installation & Setup Guide 🛠️

Follow these steps to deploy the n8n Urban Design Automation System.

## Prerequisites
- Docker and Docker Compose installed on your server or local machine.
- A WordPress site with REST API enabled.
- A Google Gemini API Key.
- (Optional) A domain name pointing to your server for n8n webhooks.

## Step 1: Clone or Set up the Directory
If you haven't already, clone this repository or create the project directory structure:
```bash
git clone <repository_url>
cd n8n-urban-design
```

## Step 2: Configure Environment Variables
Copy the `.env.example` file to `.env`:
```bash
cp .env.example .env
```

Open `.env` in your text editor and fill in your details:
- **GEMINI_API_KEY**: Get this from Google AI Studio.
- **WORDPRESS_URL**: Your site URL (e.g., `https://myurbandesignsite.com`).
- **WORDPRESS_USERNAME**: Your admin/editor username.
- **WORDPRESS_APP_PASSWORD**: Generate an Application Password in WP (Users > Profile > Application Passwords).

## Step 3: Start the Docker Containers
Run the following command to start n8n in the background:
```bash
docker-compose up -d
```

## Step 4: Import the n8n Workflow
1. Open n8n in your browser (e.g., `http://localhost:5678` or your configured domain).
2. Create an account/login if prompted.
3. In the left sidebar, go to **Workflows** and click **Add Workflow**.
4. In the top right menu, click **Import from File**.
5. Select the `workflows/urban_design_automation.json` file.
6. The workflow will load. Ensure that the HTTP Request nodes for Gemini and WordPress are properly referencing your environment variables.
7. Click **Save** and then activate the workflow using the toggle in the top right.

## Maintenance
To view logs:
```bash
docker-compose logs -f n8n
```

To update n8n to the latest version:
```bash
docker-compose pull
docker-compose up -d
```
