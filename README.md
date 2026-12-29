# AI Task Organiser

A clean, modern task management application built with React, TypeScript and Tailwind CSS, with AI-powered suggestions to help users organise their work.

**Live Demo:** https://ai-task-organiser-rgvb.vercel.app/

**GitHub Repository:** https://github.com/vansh75sharma-design/ai-task-organiser

## Features

- Create, edit and delete tasks.
- Set priorities and deadlines.
- Mark tasks as completed.
- Search, filter and sort tasks.
- Track task statistics.
- Save tasks locally using browser storage.
- Export and import tasks using JSON backups.
- Generate AI-powered task suggestions using Gemini.

## Technology Stack

- React
- TypeScript
- Tailwind CSS
- Vite
- Gemini API
- Vercel

## Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/vansh75sharma-design/ai-task-organiser.git
   ```
2. Open the project folder:
   ```bash
   cd ai-task-organiser
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

## AI Configuration

The AI suggestions feature uses a server-side Vercel API route.

Add your `GEMINI_API_KEY` as a Vercel Environment Variable. Never expose your API key in frontend code or commit it to GitHub.

The task management features can still be used without AI configuration.

## Data Storage

Tasks are stored in the browser's local storage. They are not automatically synced between devices or browsers. Use JSON export to create backups.

## Deployment

This project is deployed using Vercel.

## About

Created as a practical portfolio project to explore modern web development and AI integration.

**Developer:** Vansh Sharma
