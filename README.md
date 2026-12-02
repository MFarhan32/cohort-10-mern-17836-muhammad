# Notes App

A full-stack Notes Application developed as part of Cohort 10 MERN training. The application allows users to manage their personal notes through a simple and organized interface.

## Features

- Create new notes
- View existing notes
- Update notes
- Delete notes
- User-specific notes
- Search notes
- Filter notes by tag
- Filter notes by date range
- Persistent data storage
- REST API-based backend
- Responsive web interface

## Tech Stack

### Frontend
- React.js
- JavaScript / TypeScript
- HTML5
- CSS

### Backend
- Node.js
- Express.js
- TypeScript

### Database
- MySQL

### Other Tools
- Git
- GitHub
- npm
- REST APIs

## Project Structure

```text
cohort-10-mern-17836-muhammad/
│
├── backend/
│   ├── src/
│   │   ├── repositories/
│   │   └── ...
│   ├── tests/
│   └── ...
│
├── frontend/
│   └── ...
│
├── README.md
└── ...
```

## Backend

The backend provides the API and handles application logic, database operations, and note management.

The notes repository supports operations such as retrieving notes for a specific user and applying filters including:

- Search
- Tags
- Start date
- End date

## API

The backend exposes REST API endpoints for managing notes and related application functionality.

The API follows standard CRUD principles:

- **Create** — Add a new note
- **Read** — Retrieve notes
- **Update** — Modify an existing note
- **Delete** — Remove a note

## Installation

Clone the repository:

```bash
git clone https://github.com/MFarhan32/cohort-10-mern-17836-muhammad.git
```

Navigate to the project directory:

```bash
cd cohort-10-mern-17836-muhammad
```

Install the required dependencies for the relevant application directories:

```bash
npm install
```

## Environment Variables

Create the required `.env` file according to the project's configuration.

Database and application configuration should be provided through environment variables rather than hard-coded values.

## Running the Project

Start the development server using the project's configured npm scripts.

For example:

```bash
npm run dev
```

If the frontend and backend use separate package directories, run the corresponding command from each directory.

## Testing

The backend includes automated tests for important application functionality, including repository-level operations.

Run the project's test command:

```bash
npm test
```

TypeScript type checking can be performed with:

```bash
npm run typecheck
```

## Development

This project was developed as part of the Cohort 10 MERN training assignment, with emphasis on:

- Full-stack application development
- REST API development
- Database integration
- TypeScript
- Repository pattern
- Testing
- Git and GitHub workflow
- Code review and pull requests

## Author

**Muhammad Farhan**

BS Computer Science  
COMSATS University Islamabad, Lahore Campus

GitHub: [MFarhan32](https://github.com/MFarhan32)
