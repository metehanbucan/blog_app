# Blog App (Flutter)

A cross-platform mobile and web blog application built with **Flutter**, **Clean Architecture**, **BLoC**, and **Supabase**, featuring offline caching with **Hive**.

## Features

- **Authentication (`features/auth`):** User sign-up, login, and session persistence via Supabase Auth
- **Blog Management (`features/blog`):** Create, upload images (`image_picker`), and read blog posts
- **Offline Support:** Local caching with **Hive** and network state monitoring via `internet_connection_checker_plus`
- **Clean Architecture:** Separation of domain, data, and presentation layers with functional error handling (`fpdart`) and dependency injection (`get_it`)

## Tech Stack

- **Framework:** Flutter (Dart SDK `^3.12.2`)
- **State Management:** `flutter_bloc`
- **Backend & Storage:** `supabase_flutter`
- **Local Cache:** `hive`, `path_provider`
- **DI & Functional Programming:** `get_it`, `fpdart`
- **Environment Config:** `flutter_dotenv`

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/metehanbucan/blog_app.git
   cd blog_app
   ```

2. Create a `.env` file in the project root with your Supabase credentials:
   ```env
   SUPABASE_URL=your_supabase_url
   SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

3. Install dependencies and run the app:
   ```bash
   flutter pub get
   flutter run
   ```

## Project Structure

```text
lib/
├── core/                  # Shared theme, utilities, error handling, network checker
├── features/
│   ├── auth/              # Authentication feature (data, domain, presentation)
│   └── blog/              # Blog posts feature (data, domain, presentation)
├── init_dependiences.dart # Dependency injection setup (get_it)
└── main.dart              # Application entry point
```
