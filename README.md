# Personal Profile App

A simple HTTP server built with **Node.js** and **Express** that serves profile information about Camper Bot.

This project was built as part of the [freeCodeCamp](https://www.freecodecamp.org/) Back End Development and APIs curriculum.

## Routes

| Method | Path           | Response                                      |
|--------|----------------|-----------------------------------------------|
| GET    | `/`            | `Welcome to Camper Bot's homepage!`           |
| GET    | `/hobbies`     | `I cycle, go boating, and play guitar.`       |
| GET    | `/skills`      | `JavaScript, Node.js, and Express.js!`        |
| GET    | `/api/profile` | JSON object with name, hobbies and skills     |

### Example response for `/api/profile`

```json
{
  "name": "Camper Bot",
  "hobbies": ["cycling", "boating", "guitar"],
  "skills": ["JavaScript", "Node.js", "Express.js"]
}
```

## Tech Stack

- Node.js
- Express.js

## Installation

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
npm install
```

## Usage

```bash
node index.js
```

The server runs on `http://localhost:3000`.
