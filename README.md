# Chat Application

A simple real-time chat application built with a Go (Gin) backend and a React frontend, using SQLite for data persistence.

## Features

- **User Authentication:** Create an account and log in.
- **Channels:** Create and join different chat channels.
- **Messaging:** Send and receive messages in real-time (via polling/incremental updates).
- **Session Management:** Persists login state using local storage.

## Tech Stack

- **Backend:** [Go](https://golang.org/) with [Gin Web Framework](https://gin-gonic.com/)
- **Frontend:** [React](https://reactjs.org/) (built with Create React App)
- **Database:** [SQLite](https://www.sqlite.org/)

## Getting Started

### Prerequisites

- [Go](https://golang.org/doc/install) (version 1.20 or later recommended)
- [Node.js](https://nodejs.org/) and [npm](https://www.npmjs.com/)
- [SQLite3](https://www.sqlite.org/download.html)

### Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/abhyuday-fr/chat-application.git
    cd chat-application
    ```

2.  **Initialize the database:**
    Use the provided `schema.sql` to create the SQLite database:
    ```bash
    sqlite3 database.db < schema.sql
    ```

3.  **Build the Frontend:**
    Navigate to the `chat-ui` directory, install dependencies, and create a production build:
    ```bash
    cd chat-ui
    npm install
    npm run build
    cd ..
    ```

4.  **Run the Backend:**
    From the root directory, start the Go server:
    ```bash
    go run main.go
    ```
    The application will be available at `http://localhost:8080`.

## Development

To run the frontend in development mode with hot-reloading:

1.  Start the Go backend (as described above).
2.  In a separate terminal, navigate to `chat-ui` and run:
    ```bash
    npm start
    ```
    The dev server will proxy API requests to `http://localhost:8080` via `setupProxy.js`.

## API Endpoints

- `POST /users`: Register a new user.
- `POST /login`: Authenticate a user.
- `GET /channels`: List all available channels.
- `POST /channels`: Create a new channel.
- `GET /messages`: List messages for a specific channel (query params: `channel_id`, `last_message_id`).
- `POST /messages`: Post a new message.

## Project Structure

- `main.go`: Backend entry point, API handlers, and static file serving.
- `schema.sql`: Database schema definition.
- `chat-ui/`: React frontend source code.
- `vendor/`: Backend dependencies.
