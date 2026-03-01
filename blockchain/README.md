# Go Blockchain Book Checkout

A simple, lightweight blockchain implementation in Go designed to track book checkout events. This project demonstrates the core concepts of a blockchain, including block hashing, validation, and a RESTful API interface.

## Features

- **Blockchain Core**: Implements blocks with SHA-256 hashing and sequential validation.
- **Genesis Block**: Automatic generation of the initial block in the chain.
- **REST API**: Built with `gorilla/mux` to interact with the blockchain over HTTP.
- **Book Management**: Utility to generate unique book IDs using MD5 hashing based on ISBN and publish dates.

## Prerequisites

- Go (version 1.16 or later recommended)
- Gorilla Mux package

## Installation

1. Clone the repository to your local machine.
2. Navigate to the project directory:
   ```bash
   cd blockchain
   ```
3. Install the dependencies:
   ```bash
   go get github.com/gorilla/mux
   ```

## Running the Application

Start the server by running:

```bash
go run main.go
```

The server will start listening on `http://localhost:3000`.

## API Endpoints

### 1. Get Blockchain
**Endpoint**: `GET /`  
Returns the entire chain of blocks in JSON format.

### 2. Add Checkout Record
**Endpoint**: `POST /`  
Adds a new block to the blockchain representing a book checkout.

**Payload**:
```json
{
    "book_id": "unique-id",
    "user": "John Doe",
    "checkout_date": "2023-10-27",
    "is_genesis": false
}
```

### 3. Create New Book ID
**Endpoint**: `POST /new`  
Generates a unique ID for a book based on its ISBN and Publish Date.

**Payload**:
```json
{
    "isbn": "978-3-16-148410-0",
    "title": "The Go Programming Language",
    "author": "Alan A. A. Donovan",
    "publish_date": "2015-10-26"
}
```

## Technical Details

- **Hashing**: Blocks are hashed using SHA-256, incorporating the position, timestamp, and data.
- **Validation**: Each new block is validated against the previous block's hash and position before being added to the chain.
- **Storage**: The current implementation uses an in-memory slice to store the blockchain.