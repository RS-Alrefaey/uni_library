# University Library Management System

A web application for managing a university library. It tracks book titles, physical copies, students, staff, and borrowing records.

## Features

- Add, search, edit, and manage books.
- Track the total and available copies of each book.
- View student and staff records.
- Record loans and returns.
- View library activity and reports.

## Technology Stack

| Component | Technology |
| --- | --- |
| Frontend | React and Vite |
| Backend | PHP |
| Database | MySQL 8.4 |
| Local services | Docker Compose |

## Project Structure

| Path | Contents |
| --- | --- |
| `FRONTEND/` | React application |
| `library-api/` | PHP API endpoints |
| `database/` | Database schema, sample data, and SQL queries |
| `docs/` | ER diagram and relational schema |
| `docker-compose.yml` | MySQL and PHP service configuration |
| `.env.example` | Template for local environment variables |

## Getting Started

### Prerequisites

- Docker Desktop
- Node.js and npm

### 1. Configure the environment

Open a terminal in the project root, where `docker-compose.yml` is located. Create `.env` from the example file.

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS or Linux**

```bash
cp .env.example .env
```

Open `.env` and set `MYSQL_ROOT_PASSWORD`. Keep `.env` out of version control.

### 2. Start MySQL and PHP

Make sure Docker Desktop is running, then run these commands from the project root:

```bash
docker compose up -d --build
docker compose ps
```

On the first startup with an empty database volume, MySQL runs `01_Database_Schema.sql` and `02_Sample_Data.sql` to create the tables and load sample data.

### 3. Start the frontend

Open a second terminal in the project root and run:

```bash
cd FRONTEND
npm ci
npm run dev
```

Open the local URL printed by Vite, usually [http://localhost:5173](http://localhost:5173).

### 4. Verify the setup

Open [http://localhost:8080/books/read.php](http://localhost:8080/books/read.php). A JSON response containing book data confirms that the PHP API can read from MySQL. Then open **Books** in the React application to check that the interface displays the records.

## Database

The `uni_library` database contains five tables.

| Table | Purpose |
| --- | --- |
| `BOOK` | Stores book titles and their details |
| `BOOK_COPY` | Tracks individual physical copies and their status |
| `STUDENT` | Stores student records |
| `STAFF` | Stores staff records |
| `BORROWING` | Records loan and return transactions |

To connect using MySQL Workbench, use these settings:

| Setting | Value |
| --- | --- |
| Host | `127.0.0.1` |
| Port | `3307` |
| Schema | `uni_library` |
| Username | `root` |
| Password | The `MYSQL_ROOT_PASSWORD` value in `.env` |

## Stop the Application

Press `Ctrl+C` in the frontend terminal to stop Vite. From the project root, stop the Docker services:

```bash
docker compose stop
```

The database volume preserves your data between runs. Start the services again with `docker compose up -d`.