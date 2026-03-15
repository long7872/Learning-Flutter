# Learning-Flutter

A Dart workspace project for learning Flutter and Dart development. This repository contains a collection of Dart packages that demonstrate various concepts and build a CLI tool for interacting with Wikipedia.

## About

This project serves as a learning resource for Dart and Flutter development, featuring:

- **Dartpedia CLI**: A command-line tool for searching and retrieving Wikipedia articles
- Modular package structure demonstrating Dart workspace organization
- Integration with external APIs (Wikipedia API)
- Command-line interface development with argument parsing
- Error handling and logging

## Project Structure

```
Learning-Flutter/
├── LICENSE
├── README.md
└── dartpedia/
    ├── pubspec.yaml
    ├── cli/
    │   ├── analysis_options.yaml
    │   ├── CHANGELOG.md
    │   ├── pubspec.yaml
    │   ├── README.md
    │   ├── bin/
    │   │   └── cli.dart
    │   ├── lib/
    │   │   ├── cli.dart
    │   │   └── src/
    │   │       ├── logger.dart
    │   │       └── commands/
    │   │           ├── get_article.dart
    │   │           └── search.dart
    │   ├── logs/
    │   │   └── 2026_3_7_errors.txt
    │   └── test/
    ├── command_runner/
    │   ├── analysis_options.yaml
    │   ├── CHANGELOG.md
    │   ├── pubspec.yaml
    │   ├── README.md
    │   ├── example/
    │   │   └── command_runner_example.dart
    │   └── lib/
    │       ├── command_runner.dart
    │       └── src/
    │           ├── arguments.dart
    │           ├── command_runner_base.dart
    │           ├── console.dart
    │           ├── exceptions.dart
    │           └── help_command.dart
    └── wikipedia/
        ├── analysis_options.yaml
        ├── CHANGELOG.md
        ├── pubspec.yaml
        ├── README.md
        ├── bin/
        ├── lib/
        │   ├── wikipedia.dart
        │   └── src/
        │       ├── api/
        │       │   ├── get_article.dart
        │       │   ├── search.dart
        │       │   └── summary.dart
        │       └── model/
        │           ├── article.dart
        │           ├── search_results.dart
        │           ├── summary.dart
        │           └── title_set.dart
        └── test/
            ├── model_test.dart
            └── test_data/
                ├── cat_extract.json
                ├── dart_lang_summary.json
                └── open_search_response.json
```

This workspace contains three main packages:

### Packages

- **`cli/`** - The main command-line application
  - Entry point: `bin/cli.dart`
  - Commands: search, get article
  - Dependencies: `command_runner`, `wikipedia`, `logging`

- **`command_runner/`** - Custom command runner library
  - Provides base command functionality
  - Argument parsing and help generation

- **`wikipedia/`** - Wikipedia API wrapper
  - API clients for search, article retrieval, and summaries
  - Data models for API responses
  - HTTP client integration

## Getting Started

### Prerequisites

- Dart SDK ^3.10.3
- Internet connection (for Wikipedia API calls)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/long7872/Learning-Flutter.git
   cd Learning-Flutter
   ```

2. Install dependencies:
   ```bash
   dart pub get
   ```

### Running the CLI

Navigate to the cli package and run:

```bash
cd dartpedia/cli
dart run bin/cli.dart --help
```

## Usage

### Search for Articles

Search for Wikipedia articles matching a query:

```bash
dart run bin/cli.dart search "Dart programming"
```

With "I'm feeling lucky" flag to get the top result's summary:

```bash
dart run bin/cli.dart search "Flutter" --im-feeling-lucky
```

### Get Article Content

Retrieve the full content of a specific article:

```bash
dart run bin/cli.dart article "Dart (programming language)"
```

## Testing

Run tests for all packages:

```bash
# From the root directory
dart test
```

Or run tests for specific packages:

```bash
cd dartpedia/cli
dart test

cd ../wikipedia
dart test
```

## Features

- ✅ Wikipedia search functionality
- ✅ Article content retrieval
- ✅ Command-line interface with help
- ✅ Error logging and handling
- ✅ Modular package architecture
- ✅ Comprehensive test coverage

## Contributing

This is a learning project, but contributions are welcome! Feel free to:

- Report issues
- Suggest improvements
- Submit pull requests

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

**Khánh Long** - [GitHub](https://github.com/long7872)

---

*Built with ❤️ using Dart and Flutter*