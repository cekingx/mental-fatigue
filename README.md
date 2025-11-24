# Mental Fatigue Checklist

A simple, interactive HTML tool to help you assess your mental fatigue level and decide whether to push through or take a break.

## Overview

This self-assessment checklist helps you identify signs of mental fatigue across four key categories:
- Physical Signals (focus issues, eye strain, physical tiredness)
- Mental Signals (difficulty concentrating, mistakes, decision-making challenges)
- Emotional Signals (irritability, pessimism, emotional flatness)
- Substance & Behavior Changes (increased cravings, compulsive behaviors)

## Features

- **Dynamic Scoring**: Real-time fatigue score updates as you check items (0-16 scale)
- **Color-Coded Feedback**: Visual indicators showing fatigue levels:
  - Green (0-4): Low fatigue
  - Orange (5-9): Moderate fatigue - consider rest
  - Red (10+): High fatigue - rest needed
- **Guided Assessment**: 16 specific symptoms organized into meaningful categories
- **Prevention Strategies**: Built-in tips for catching fatigue early
- **Responsive Design**: Works on desktop and mobile devices
- **Reset Functionality**: Easy one-click reset to start a new assessment

## Getting Started

### Prerequisites

- Node.js (for running the development server)
- A modern web browser

### Installation

1. Clone or download this repository
2. Install dependencies:
   ```bash
   npm install
   ```

### Running the Application

Start the development server:
```bash
npm start
```

The application will be available at `http://localhost:3000` (or the port specified by serve).

### Alternative: Open Directly

You can also open `src/index.html` directly in your browser without running a server.

## Usage

1. Read through each checklist item carefully
2. Check the boxes for symptoms you're currently experiencing
3. Watch your fatigue score update in real-time
4. Review the description and recommendations based on your score
5. Consider the "Key Question": *If I rest now, will I be more productive overall in the next few days than if I push through?*
6. Use the Reset button to clear all selections and start over

## Scoring Guide

- **0-4**: Low fatigue - You're doing well, but stay aware
- **5-9**: Moderate fatigue - Strongly consider taking a break
- **10+**: High fatigue - You need rest, not more work

## Important Reminder

**If you have to convince yourself you're not tired, you're tired.**

The fact that you're checking this list probably means you need rest.

## Prevention Tips

- Schedule rest time in your calendar like work tasks
- Do twice-daily check-ins (mid-morning and mid-afternoon)
- Ask yourself: "How hard does this feel compared to how hard it should feel?"
- Catch early signals (focus issues, emotional changes) before reaching late-stage warnings

## Technical Details

- Pure HTML/CSS/JavaScript - no frameworks required
- Self-contained single-file application
- Responsive design with mobile-first approach
- Uses CSS Grid and Flexbox for layout
- Gradient background with glassmorphism effect

## Deployment to Vercel

This project is ready to deploy to Vercel with zero configuration needed.

### Quick Deploy

**Option 1: Deploy via Vercel Dashboard**

1. Push your code to GitHub, GitLab, or Bitbucket
2. Go to [vercel.com](https://vercel.com) and sign up/login
3. Click "Add New" → "Project"
4. Import your Git repository
5. Vercel will auto-detect the configuration from `vercel.json`
6. Click "Deploy"

**Option 2: Deploy via Vercel CLI**

```bash
# Install Vercel CLI globally
npm install -g vercel

# Login to Vercel
vercel login

# Deploy (from project directory)
vercel

# Deploy to production
vercel --prod
```

### Configuration

The project includes a `vercel.json` configuration file that:
- Sets the output directory to `src/` (where index.html is located)
- Configures rewrites to ensure all routes serve the index.html
- Adds security headers for production

No build process is required - the static HTML file is served directly.

### Environment

- **Framework Preset**: Other (static HTML)
- **Build Command**: None
- **Output Directory**: src
- **Node.js Version**: >=18.x

## Project Structure

```
mental-fatigue/
├── src/
│   └── index.html          # Main application file
├── .gitignore              # Git ignore file
├── vercel.json             # Vercel deployment configuration
├── package.json            # Project dependencies
└── README.md              # This file
```

## License

ISC

## Contributing

This is a personal tool, but feel free to fork and customize it for your own needs.

## Acknowledgments

Based on mental health and productivity research about recognizing and preventing burnout.
