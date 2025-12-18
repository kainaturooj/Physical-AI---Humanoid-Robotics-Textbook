# Quickstart Guide: ROS 2 Fundamentals for Humanoid Robots

## Overview
This guide will help you set up and run the Docusaurus-based technical book on ROS 2 fundamentals for humanoid robots.

## Prerequisites
- Node.js (v18 or higher)
- npm or yarn package manager
- Git

## Setup Instructions

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Install Dependencies
```bash
cd book_frontend
npm install
```

### 3. Start the Development Server
```bash
npm start
```

This command starts a local development server and opens the documentation in your browser. Most changes are reflected live without restarting the server.

### 4. Build for Production
```bash
npm run build
```

This command generates static content into the `build` directory and can be served using any static hosting service.

## Docusaurus Configuration

The site configuration is located in `docusaurus.config.js` and includes:

- Site metadata (title, tagline, URL)
- Theme configuration
- Navigation sidebar for the ROS 2 fundamentals module
- Plugin configurations (search, sitemap, etc.)

## Content Structure

The ROS 2 fundamentals module is located in the `docs/module1-ros2-fundamentals/` directory:

```
docs/
└── module1-ros2-fundamentals/
    ├── index.md          # Module overview
    ├── ch1-ros2-basics.md  # Chapter 1: ROS 2 Basics
    └── ch2-ai-agents-urdf.md  # Chapter 2: Connecting AI Agents with rclpy & URDF
```

## Navigation

The navigation sidebar is configured in `sidebars.js` and includes the two chapters in the correct learning order.

## Customization

To customize the site:
1. Edit the configuration in `docusaurus.config.js`
2. Modify React components in the `src/` directory
3. Update CSS styles in the `src/css/` directory
4. Add or modify content in the `docs/` directory

## Deployment

The site can be deployed to GitHub Pages, Netlify, Vercel, or any static hosting service. For GitHub Pages deployment, use:

```bash
GIT_USER=<Your GitHub username> USE_SSH=true npm run deploy
```