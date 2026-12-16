# Turners Car Insurance Checker

A web application project named **Turners Car Insurance Checker**, built using React and Vite, with an Express backend.

## Technologies Used

- **React 19** – Frontend user interface.
- **Vite 8** – Frontend development server and build tool.
- **Express 5** – Backend server.
- **Node.js** – JavaScript runtime.
- **JavaScript (ES Modules)** – Application development.
- **Oxlint** – Code linting.
- **dotenv** – Environment variable configuration.

## Project Structure

```text
turners_car_insurance_checker/
│
├── public/          # Public static assets
├── server/          # Backend server
│   └── index.js     # Express server entry point
├── src/             # Frontend application source
├── index.html       # Main HTML entry point
├── package.json     # Dependencies and scripts
├── package-lock.json
├── vite.config.js   # Vite configuration
└── .gitignore
```

## Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/xeraider/turners_car_insurance_checker.git
```

Navigate into the project directory:

```bash
cd turners_car_insurance_checker
```

Install dependencies:

```bash
npm install
```

## Running the Application

The frontend and backend have separate start commands.

### Start the frontend

```bash
npm run dev
```

### Start the backend

Open another terminal in the project directory and run:

```bash
npm run server
```

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Vite development server. |
| `npm run server` | Starts the Express backend using `server/index.js`. |
| `npm run build` | Builds the frontend for production. |
| `npm run preview` | Previews the production build. |
| `npm run lint` | Runs Oxlint to check the code. |

## Project Status

This repository contains a React frontend and an Express backend. Refer to the application source code for the implemented functionality and insurance-checking logic.

## Author

Developed by [xeraider](https://github.com/xeraider).
