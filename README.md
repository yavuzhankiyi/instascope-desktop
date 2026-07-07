# InstaScope Desktop

An early-stage desktop-oriented Instagram analytics project built with React and Vite.

The goal of the project is to provide a local analytics interface for imported Instagram account data, including follower relationships, engagement insights, media analysis, and export tools.

> This repository is currently under development. The existing version contains the initial frontend setup and project foundation.

## Planned Features

- Followers and following analysis
- Non-followers and mutual connections
- Ghost follower detection
- Post and media engagement insights
- Likes and interaction analysis
- Instagram data import from JSON and HTML files
- Search and filtering
- Analytics dashboards and charts
- Data export
- AI-assisted insights
- Electron-based desktop packaging

## Current Status

The repository currently includes:

- React frontend foundation
- Vite development environment
- ESLint configuration
- Initial asset and styling structure

Core analytics modules and Electron integration are planned for future development.

## Technologies

| Area | Technology |
|---|---|
| Frontend | React |
| Build Tool | Vite |
| Language | JavaScript |
| Styling | CSS |
| Code Quality | ESLint |
| Planned Desktop Runtime | Electron |
| Planned State Management | Zustand |
| Planned Charts | Chart.js |

## Project Structure

```text
instascope-desktop/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
git clone https://github.com/yavuzhankiyi/instascope-desktop.git
cd instascope-desktop/frontend
npm install
```

### Run the Development Server

```bash
npm run dev
```

### Build the Frontend

```bash
npm run build
```

## Roadmap

- Replace the default Vite screen with the InstaScope interface
- Add application navigation
- Build follower analysis modules
- Add Instagram export file parsers
- Add engagement dashboards
- Add media intelligence
- Add Electron integration
- Add export functionality
- Add AI Insight module

## Author

**Yavuzhan Kıyı**

- GitHub: [@yavuzhankiyi](https://github.com/yavuzhankiyi)
- LinkedIn: [Yavuzhan Kıyı](https://www.linkedin.com/in/yavuzhan-kiyi-a35a34274)