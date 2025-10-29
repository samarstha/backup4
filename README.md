# FastApps - AI-Powered Website Generator

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app) that uses AI to generate complete websites based on user prompts.

## 🚀 Quick Start Guide

### Steps to Run the FastApps Project Locally

#### 1️⃣ Clone and Setup the Project

1. Navigate to the project directory:
```bash
cd fastapps
```

2. Pull the latest changes and switch to the web-generator branch:
```bash
git pull origin web-generator
git checkout web-generator
```

3. (Optional) Create your own branch for development:
```bash
git checkout -b your-branch-name
```

#### 2️⃣ Install Dependencies and Start the App

1. Install required dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open the application in your browser and log in.
4. After logging in, you should be redirected to the `/generate` route.

#### 3️⃣ Using the Website Generator

On the `/generate` page, you should see a form with the following fields:

- **Project Name** – Name of the project to generate
- **System Prompt** – Instructions for AI-generated content
- **User Prompt** – User prompt to generate site
- **Model** – AI model selection
- **File Upload** – (Single image only) Upload an image for the generation process

1. Fill in the form and submit
2. The generation process will begin (may take a few minutes)
3. If it fails, it may be due to an invalid response. Retry with adjusted inputs

#### 4️⃣ Accessing the Generated Website

After successful generation:

1. Navigate to the project directory:
```bash
cd fastapps/sites/
```

2. Locate the newly created Next.js project inside the `sites/` directory. The folder will be named after the project name you provided.

3. Enter the generated project folder:
```bash
cd your-project-name
```

4. Install dependencies:
```bash
npm install
```

5. Start the generated website:
```bash
npm run dev
```

6. Open your browser and visit `http://localhost:3000` to view the generated site.

### 🔍 Code Structure

| Component | File Path |
|-----------|-----------|
| API (Handles site creation request) | `src/app/api/create-site.ts` |
| UI (Website generator page) | `src/app/generate/page.tsx` |

To explore the service files, navigate through the above main files.

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deployment Options

### Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

### Deploy on Kubernetes

This project is configured for deployment on Kubernetes. The deployment configuration files and scripts are located in the `k8s` directory.

#### Manual Deployment

To deploy the application manually, run:

```bash
./k8s/deploy.sh
```

#### CI/CD Deployment

The application is also configured for CI/CD deployment using GitHub Actions. The workflow is defined in `.github/workflows/deploy.yml`.

For more details on Kubernetes deployment, see the [Kubernetes deployment documentation](./k8s/README.md).
# backup4
