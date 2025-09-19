# oddball-code-challenge-repo-1758293526102-bergman-engineer

# Coding Challenge

## Problem Description
Josh, for the Engineer position, you will be tasked with building a simple Rust web application using Actix-web to manage a collection of books. This challenge is designed to test your skills at an intermediate level. You will implement a RESTful API that allows users to create, read, update, and delete book records.

## Requirements
- Implement a RESTful API with the following endpoints:
  - `GET /books`: Retrieve a list of all books.
  - `GET /books/{id}`: Retrieve a single book by its ID.
  - `POST /books`: Create a new book.
  - `PUT /books/{id}`: Update an existing book.
  - `DELETE /books/{id}`: Delete a book.
- Each book should have at least the following fields:
  - `id` (integer, auto-generated)
  - `title` (string)
  - `author` (string)
  - `published_year` (integer)
- Use serialization/deserialization for JSON data.
- Ensure proper error handling for invalid requests.
- Write unit tests for each endpoint.

## Technical Specifications  
- Programming Language: Rust
- Framework: Actix-web
- Database: In-memory storage (use a vector for simplicity)
- Testing Framework: Built-in Rust testing framework
- The application should be completable in 90 minutes.

## Starter Files

### File 1: `main.rs`
```rust
use actix_web::{web, App, HttpServer, HttpResponse, Responder};
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Clone)]
struct Book {
    id: usize,
    title: String,
    author: String,
    published_year: i32,
}

struct AppState {
    books: Vec<Book>,
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    let state = web::Data::new(AppState { books: Vec::new() });
    
    HttpServer::new(move || {
        App::new()
            .app_data(state.clone())
            .route("/books", web::get().to(get_books))
            .route("/books", web::post().to(create_book))
            .route("/books/{id}", web::get().to(get_book))
            .route("/books/{id}", web::put().to(update_book))
            .route("/books/{id}", web::delete().to(delete_book))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}

async fn get_books(state: web::Data<AppState>) -> impl Responder {
    HttpResponse::Ok().json(&state.books)
}

async fn create_book(book: web::Json<Book>, state: web::Data<AppState>) -> impl Responder {
    // Intentional bug: Not handling id assignment properly
    state.books.push(book.into_inner());
    HttpResponse::Created().finish()
}

async fn get_book(web::Path(id): web::Path<usize>, state: web::Data<AppState>) -> impl Responder {
    // Intentional bug: No error handling if book not found
    HttpResponse::Ok().json(&state.books[id])
}

async fn update_book(web::Path(id): web::Path<usize>, book: web::Json<Book>, state: web::Data<AppState>) -> impl Responder {
    // Intentional bug: Not updating correctly
    state.books[id] = book.into_inner();
    HttpResponse::Ok().finish()
}

async fn delete_book(web::Path(id): web::Path<usize>, state: web::Data<AppState>) -> impl Responder {
    // Intentional bug: Not removing correctly
    state.books.remove(id);
    HttpResponse::Ok().finish()
}
```

### File 2: `Cargo.toml`  
```toml
[package]
name = "book_api"
version = "0.1.0"
edition = "2018"

[dependencies]
actix-web = "4.0"
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

## Sample Data (if applicable)
N/A

## Evaluation Criteria
- Correctness of implemented API endpoints.
- Quality of code (readability, structure).
- Proper use of Rust features and Actix-web framework.
- Handling of edge cases and errors.

## Submission Instructions
Submit your project as a zip file containing the `main.rs` and `Cargo.toml` files. Ensure that your code compiles and runs correctly.