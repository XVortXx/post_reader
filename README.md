# Post Reader 📱

A Flutter mobile application built as part of the **Smart Mobile App Development with AI** course at Kinneret Academic College. The app demonstrates asynchronous REST API integration using the `http` package to fetch and create posts via [JSONPlaceholder](https://jsonplaceholder.typicode.com).

## Features
- **Fetch Posts (`GET`):** Retrieves a list of 100 posts asynchronously with a 10-second timeout and HTTP status code validation.
- **State Management UI:** Uses `FutureBuilder` to cleanly handle loading (`CircularProgressIndicator`), error (with a `Retry` button), and data states.
- **Pull-to-Refresh:** Supports refreshing the post list via `RefreshIndicator`.
- **Create Post (`POST`):** Sends a new post payload as JSON and displays a confirmation `SnackBar` with the newly assigned post ID (`#101`).

## Project Structure
```text
lib/
├── main.dart          # UI layer, FutureBuilder, and user interactions
├── api_service.dart   # Network layer handling GET and POST requests
└── post.dart          # Post data model with fromJson() and toJson() serialization
