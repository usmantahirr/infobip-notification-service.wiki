# Contributing Guidelines

## Overview

Thank you for your interest in contributing to the Infobip Notification Service! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md). Please read it carefully before contributing.

## Getting Started

### 1. Fork the Repository

1. Visit the [GitHub repository](https://github.com/usmantahirr/infobip-notification-service)
2. Click the "Fork" button in the top-right corner
3. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/infobip-notification-service.git
   cd infobip-notification-service
   ```

### 2. Set Up Development Environment

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create environment file:

   ```bash
   cp .env.example .env
   ```

3. Configure your environment variables:
   ```env
   NODE_ENV=development
   PORT=3000
   INFOBIP_API_KEY=your_api_key
   INFOBIP_BASE_URL=your_base_url
   ```

### 3. Create a Branch

1. Create a new branch for your feature:

   ```bash
   git checkout -b feature/your-feature-name
   ```

2. For bug fixes:
   ```bash
   git checkout -b fix/your-bug-fix
   ```

## Development Guidelines

### 1. Code Style

- Follow the project's ESLint configuration
- Use TypeScript for all new code
- Follow the existing code style and patterns
- Use meaningful variable and function names
- Add comments for complex logic

### 2. Testing

- Write unit tests for new features
- Ensure all tests pass before submitting
- Maintain or improve test coverage
- Include integration tests for API changes

### 3. Documentation

- Update README.md if needed
- Add JSDoc comments for new functions
- Update API documentation for changes
- Include examples for new features

### 4. Commit Messages

Follow the conventional commits format:

```
type(scope): description

[optional body]

[optional footer]
```

Types:

- feat: New feature
- fix: Bug fix
- docs: Documentation changes
- style: Code style changes
- refactor: Code refactoring
- test: Adding or updating tests
- chore: Maintenance tasks

Example:

```
feat(api): add rate limiting middleware

- Implement rate limiting using Redis
- Add configuration options
- Update documentation

Closes #123
```

## Pull Request Process

### 1. Before Submitting

1. Update your branch with main:

   ```bash
   git fetch origin
   git rebase origin/main
   ```

2. Run tests:

   ```bash
   npm test
   ```

3. Check code style:
   ```bash
   npm run lint
   ```

### 2. Creating Pull Request

1. Push your changes:

   ```bash
   git push origin feature/your-feature-name
   ```

2. Create a Pull Request on GitHub:
   - Use a clear title
   - Provide a detailed description
   - Link related issues
   - Include screenshots if applicable

### 3. Pull Request Template

```markdown
## Description

[Describe your changes]

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing

- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Checklist

- [ ] Code follows project style
- [ ] Documentation updated
- [ ] Tests pass
- [ ] No new dependencies added
- [ ] Breaking changes documented
```

## Review Process

### 1. Code Review Guidelines

- Review code for:
  - Functionality
  - Performance
  - Security
  - Test coverage
  - Documentation
  - Code style

### 2. Responding to Feedback

- Address all review comments
- Make requested changes
- Push updates to your branch
- Keep the PR updated with main

## Release Process

### 1. Versioning

Follow semantic versioning:

- MAJOR: Breaking changes
- MINOR: New features
- PATCH: Bug fixes

### 2. Changelog

Update CHANGELOG.md:

```markdown
## [version] - YYYY-MM-DD

### Added

- New feature 1
- New feature 2

### Changed

- Updated feature 1
- Updated feature 2

### Fixed

- Bug fix 1
- Bug fix 2
```

## Getting Help

### 1. Questions

- Open an issue for questions
- Use the discussions tab
- Join our community chat

### 2. Resources

- [Project Documentation](Home)
- [API Documentation](API-Documentation)
- [Architecture Overview](Architecture-Overview)
- [Deployment Guide](Deployment-Guide)

## Recognition

Contributors will be recognized in:

- CHANGELOG.md
- CONTRIBUTORS.md
- Release notes

## License

By contributing, you agree that your contributions will be licensed under the project's [MIT License](LICENSE).

---

<div align="center">
  <p>Last updated: March 2024</p>
</div>
