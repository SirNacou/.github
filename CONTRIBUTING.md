# Contributing

This is a collection of personal side projects. While these are primarily for personal use, contributions, suggestions, and feedback are welcome!

## Development Setup

### General Prerequisites

Depending on the project, you may need:

- **C# Projects**: .NET SDK (usually latest LTS version)
- **Go Projects**: Go 1.20+ 
- **Rust Projects**: Rust toolchain (rustc, cargo)
- **TypeScript/JavaScript Projects**: Node.js (latest LTS) and npm/yarn/pnpm

### Getting Started

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <repository-name>
   ```

2. **Install dependencies**
   
   Follow the specific instructions in the project's README, but generally:
   - C#: `dotnet restore`
   - Go: `go mod download`
   - Rust: `cargo build`
   - Node: `npm install` or `yarn install`

3. **Run tests (if available)**
   
   Check if tests exist and run them to ensure everything works:
   - C#: `dotnet test`
   - Go: `go test ./...`
   - Rust: `cargo test`
   - Node: `npm test`

## How to Contribute

### Reporting Bugs

Use the [Bug Report](.github/ISSUE_TEMPLATE/bug_report.yml) template to report bugs. Please include:
- Clear description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Environment details

### Suggesting Features

Use the [Feature Request](.github/ISSUE_TEMPLATE/feature_request.yml) template to suggest new features or enhancements.

### Asking Questions

Use the [Question](.github/ISSUE_TEMPLATE/question.yml) template if you need help or have questions.

### Submitting Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature-name`)
3. Make your changes
4. Ensure the code builds and tests pass
5. Commit your changes with a clear message
6. Push to your fork
7. Open a Pull Request using the PR template

## Code Style

- Follow the existing code style in the project
- Use meaningful variable and function names
- Comment complex logic
- Keep functions focused and single-purpose

## Questions?

Feel free to open a question issue if you need any clarification!
