# ⚡ Next.js CI/CD Workflow

<div align="center">

### Next.js • GitHub Actions • CI/CD • Automation

**A hands-on Next.js project demonstrating automated linting, dependency installation, production builds, and CI/CD workflows using GitHub Actions.**

<br>

[![Next.js](https://img.shields.io/badge/Next.js-15.1.7-000000?style=for-the-badge\&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge\&logo=typescript\&logoColor=white)](https://www.typescriptlang.org/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge\&logo=github-actions\&logoColor=white)](https://github.com/features/actions)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?style=for-the-badge\&logo=tailwind-css\&logoColor=white)](https://tailwindcss.com/)

<br>

[![GitHub Repository](https://img.shields.io/badge/Repository-View-181717?style=for-the-badge\&logo=github)](https://github.com/mahankalibhanubabu/Next-JS-Workflow)

</div>

---

## 📌 Overview

This project demonstrates how to integrate a **Next.js application with GitHub Actions** to automate the software delivery workflow.

The application is built with:

* Next.js
* React
* TypeScript
* Tailwind CSS
* ESLint
* GitHub Actions

The primary objective is to understand how source-code changes can automatically trigger validation and production builds through a CI/CD pipeline.

GitHub Actions workflows are YAML-based automated processes stored inside `.github/workflows/`.

---

# 🚀 What This Project Demonstrates

### ⚡ Continuous Integration

Automatically validate application changes when code is pushed or a pull request is created.

```text
Code Change
     │
     ▼
Git Push / Pull Request
     │
     ▼
GitHub Actions
     │
     ├── Checkout
     ├── Install Dependencies
     ├── Lint
     └── Build
```

### 🔄 Automated Builds

The project uses:

```bash
npm run build
```

which executes:

```bash
next build
```

as defined in the project's `package.json`.

### 🧪 Code Quality

ESLint can be integrated into the workflow to catch common JavaScript/TypeScript and Next.js issues before code reaches deployment.

### 🚀 Continuous Deployment Foundation

The CI workflow can be extended with a deployment job after a successful build.

```text
Developer
    │
    ▼
GitHub
    │
    ▼
GitHub Actions
    │
    ▼
Lint
    │
    ▼
Build
    │
    ▼
Deploy
    │
    ▼
Production
```

---

# 🏗️ CI/CD Architecture

```text
                         Developer
                             │
                             │ git push
                             ▼
                     ┌───────────────┐
                     │    GitHub     │
                     └───────┬───────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ GitHub Actions  │
                    └────────┬────────┘
                             │
                ┌────────────┴────────────┐
                │                         │
                ▼                         ▼
         Checkout Code              Setup Node.js
                │                         │
                └────────────┬────────────┘
                             ▼
                       npm ci
                             │
                             ▼
                       npm run lint
                             │
                             ▼
                      npm run build
                             │
                             ▼
                    Build Successful
                             │
                             ▼
                         Deploy
```

---

# 🧰 Tech Stack

| Technology        | Purpose               |
| ----------------- | --------------------- |
| ⚛️ React 19       | UI library            |
| ▲ Next.js 15      | React framework       |
| 🔷 TypeScript     | Type-safe development |
| 🎨 Tailwind CSS   | Styling               |
| 🔍 ESLint         | Code quality          |
| 📦 npm            | Dependency management |
| ⚙️ GitHub Actions | CI/CD automation      |
| 🐙 GitHub         | Source control        |

The current `package.json` confirms Next.js `15.1.7`, React `19`, TypeScript, Tailwind CSS, ESLint, and the standard `dev`, `build`, `start`, and `lint` scripts.

---

# 📁 Project Structure

```text
Next-JS-Workflow/
│
├── .github/
│   └── workflows/
│       └── nextjs-ci.yml
│
├── public/
│   └── Static assets
│
├── src/
│   └── app/
│       ├── favicon.ico
│       ├── globals.css
│       ├── layout.tsx
│       └── page.tsx
│
├── .gitignore
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── package-lock.json
├── postcss.config.mjs
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

The repository currently uses the Next.js App Router structure under `src/app`.

---

# 💻 Local Development

## Prerequisites

Install:

* Node.js
* npm
* Git

Check your versions:

```bash
node --version
npm --version
git --version
```

---

## 📥 Clone the Repository

```bash
git clone https://github.com/mahankalibhanubabu/Next-JS-Workflow.git

cd Next-JS-Workflow
```

---

## 📦 Install Dependencies

```bash
npm ci
```

For local development:

```bash
npm install
```

---

## ▶️ Start Development Server

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:3000
```

The repository's current Next.js setup uses `next dev --turbopack` for development.

---

# 🔍 Available npm Scripts

The current project defines these scripts:

### Development

```bash
npm run dev
```

Starts the Next.js development server.

### Production Build

```bash
npm run build
```

Creates an optimized production build.

### Production Server

```bash
npm run start
```

Starts the production Next.js server after a successful build.

### Lint

```bash
npm run lint
```

Runs the project's configured linting command.

---

# ⚙️ GitHub Actions

GitHub Actions workflows belong in:

```text
.github/workflows/
```

GitHub automatically discovers workflow YAML files stored in that directory.

A basic workflow for this project can be:

```yaml
name: Next.js CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:

jobs:
  build:
    name: Build Next.js Application
    runs-on: ubuntu-latest

    steps:

      - name: Checkout Repository
        uses: actions/checkout@v6

      - name: Setup Node.js
        uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Lint
        run: npm run lint

      - name: Build Application
        run: npm run build
```

---

# 🔄 Workflow Execution

When you push code:

```bash
git add .
git commit -m "Update application"
git push origin main
```

GitHub Actions automatically starts:

```text
Push
 │
 ▼
GitHub Actions
 │
 ▼
Checkout
 │
 ▼
Node.js Setup
 │
 ▼
npm ci
 │
 ▼
npm run lint
 │
 ▼
npm run build
 │
 ▼
✓ Success
```

GitHub's workflow model supports triggers such as pushes and pull requests, with jobs executed on GitHub-hosted runners.

---

# 🧪 Pull Request CI

A good CI pipeline should validate pull requests before they are merged.

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main
```

This creates:

```text
Feature Branch
      │
      ▼
Pull Request
      │
      ▼
GitHub Actions
      │
      ├── Lint
      └── Build
      │
      ▼
   Passed ✓
      │
      ▼
   Code Review
      │
      ▼
    Merge
```

This is much more useful than running CI only after code has already reached `main`.

---

# 📦 Build Artifacts

For projects where you need to preserve build output, GitHub Actions can upload artifacts.

Example:

```yaml
- name: Upload Build Artifact
  uses: actions/upload-artifact@v4
  with:
    name: nextjs-build
    path: .next
```

The artifact can then be downloaded from the GitHub Actions run.

---

# 🚀 Continuous Deployment

The next step is to connect the successful build to a deployment platform.

For a normal Next.js application, common deployment targets include:

* Vercel
* Render
* Railway
* AWS
* Google Cloud
* Azure

Next.js itself documents Vercel as one of the straightforward deployment options, while Next.js also provides deployment templates for platforms such as Render, Railway, and GitHub Pages.

A production workflow can therefore become:

```text
Developer
    │
    ▼
Git Push
    │
    ▼
GitHub Actions
    │
    ├── Checkout
    ├── Install
    ├── Lint
    ├── Test
    └── Build
           │
           ▼
       CI Passed
           │
           ▼
        Deploy
           │
           ▼
      Production
```

---

# 🔐 Secrets Management

Never put credentials directly into workflow files.

### ❌ Don't do this

```yaml
env:
  API_KEY: "my-secret-key"
```

### ✅ Use GitHub Secrets

```yaml
env:
  API_KEY: ${{ secrets.API_KEY }}
```

Store secrets under:

```text
Repository
   ↓
Settings
   ↓
Secrets and variables
   ↓
Actions
```

Typical secrets include:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
VERCEL_TOKEN
DATABASE_URL
API_KEY
```

---

# 🧠 Key GitHub Actions Concepts

| Concept    | Meaning                     |
| ---------- | --------------------------- |
| `workflow` | Complete automation process |
| `on`       | Workflow trigger            |
| `job`      | Group of related tasks      |
| `step`     | Individual task             |
| `runs-on`  | Runner environment          |
| `uses`     | Reusable GitHub Action      |
| `run`      | Shell command               |
| `needs`    | Job dependency              |
| `secrets`  | Secure credentials          |
| `artifact` | Stored workflow output      |

---

# 🛠️ Recommended CI/CD Pipeline

For this project, I'd evolve the workflow toward:

```text
                  GitHub
                     │
                     ▼
              Pull Request
                     │
                     ▼
             ┌──────────────┐
             │ GitHub Action │
             └───────┬──────┘
                     │
          ┌──────────┼──────────┐
          ▼          ▼          ▼
        Lint       Tests       Build
          │          │          │
          └──────────┼──────────┘
                     ▼
               Security Scan
                     │
                     ▼
                Build Artifact
                     │
                     ▼
                  Deploy
                     │
                     ▼
               Production
```

---

# 📈 DevOps Learning Roadmap

This repository can become the starting point for a much stronger DevOps portfolio:

```text
Next.js
   │
   ▼
Git
   │
   ▼
GitHub Actions
   │
   ├── CI
   ├── Testing
   ├── Artifacts
   └── CD
        │
        ▼
      Docker
        │
        ▼
   Container Registry
        │
        ▼
       AWS
        │
        ▼
   Infrastructure
        │
        ▼
    Terraform
        │
        ▼
   Monitoring
```

---

# 🎯 Learning Objectives

This project focuses on learning:

* Next.js application structure
* React and TypeScript
* Tailwind CSS
* npm dependency management
* Production builds
* GitHub Actions
* CI/CD fundamentals
* Workflow triggers
* GitHub-hosted runners
* Build artifacts
* Secrets management
* Automated deployment

---

# 🔮 Future Improvements

* [ ] Add automated unit tests
* [ ] Add pull-request CI
* [ ] Add build artifacts
* [ ] Add dependency caching
* [ ] Add security scanning
* [ ] Add Docker support
* [ ] Add Docker image publishing
* [ ] Add deployment to Vercel/AWS
* [ ] Add staging and production environments
* [ ] Add deployment approvals
* [ ] Add monitoring
* [ ] Add rollback strategy

---

# 👨‍💻 Author

<div align="center">

### Mahankali Bhanu Babu

**Workload Automation & DevOps Engineer**

Building at the intersection of:

**DevOps × Cloud × Automation × CI/CD × AI**

<br>

[![GitHub](https://img.shields.io/badge/GitHub-MahankaliBhanuBabu-181717?style=for-the-badge\&logo=github)](https://github.com/mahankalibhanubabu)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge\&logo=linkedin)](https://www.linkedin.com/in/mahankali-bhanubabu-devops-developer/)

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-111827?style=for-the-badge)](https://mahankali-portfolio.vercel.app/)

</div>

---

<div align="center">

### ⚡ Code → Validate → Build → Deploy

⭐ If this project helped you learn Next.js or GitHub Actions, consider giving it a star.

</div>
