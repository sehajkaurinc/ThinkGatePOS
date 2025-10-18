# Contributing to ThinkGate POS

Thank you for your interest in contributing to ThinkGate POS! This document provides guidelines and information for contributors.

## 🚀 Getting Started

### Prerequisites
- Flutter SDK 3.16.0 or higher
- Android Studio / VS Code
- Git
- Basic knowledge of Flutter/Dart

### Setting Up Development Environment

1. **Fork the repository**
   ```bash
   # Fork on GitHub, then clone your fork
   git clone https://github.com/YOUR_USERNAME/ThinkGatePOS.git
   cd ThinkGatePOS
   ```

2. **Add upstream remote**
   ```bash
   git remote add upstream https://github.com/sehajkaurinc/ThinkGatePOS.git
   ```

3. **Install dependencies**
   ```bash
   flutter pub get
   ```

4. **Run the app**
   ```bash
   flutter run
   ```

## 📝 How to Contribute

### Reporting Issues
- Use the issue templates provided
- Include detailed steps to reproduce
- Provide device information and Flutter version
- Add screenshots if applicable

### Suggesting Features
- Check existing issues first
- Provide clear use cases and benefits
- Include mockups or examples if possible

### Code Contributions

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Follow the existing code style
   - Add tests for new functionality
   - Update documentation as needed

3. **Test your changes**
   ```bash
   flutter test
   flutter analyze
   ```

4. **Commit your changes**
   ```bash
   git commit -m "feat: add your feature description"
   ```

5. **Push and create PR**
   ```bash
   git push origin feature/your-feature-name
   ```

## 📋 Code Standards

### Flutter/Dart Guidelines
- Follow [Dart Style Guide](https://dart.dev/guides/language/effective-dart/style)
- Use meaningful variable and function names
- Add comments for complex logic
- Keep functions small and focused

### File Organization
- Group related files in appropriate directories
- Use consistent naming conventions
- Keep imports organized

### Commit Messages
Use conventional commit format:
- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation
- `style:` for formatting changes
- `refactor:` for code refactoring
- `test:` for adding tests

## 🧪 Testing

### Running Tests
```bash
# Run all tests
flutter test

# Run specific test file
flutter test test/specific_test.dart

# Run with coverage
flutter test --coverage
```

### Writing Tests
- Write unit tests for business logic
- Add widget tests for UI components
- Test error handling scenarios
- Aim for good test coverage

## 📚 Documentation

### Code Documentation
- Document public APIs
- Add inline comments for complex logic
- Keep README files updated
- Update changelog for significant changes

### Pull Request Guidelines
- Provide clear description of changes
- Include screenshots for UI changes
- Reference related issues
- Ensure all tests pass
- Request review from maintainers

## 🐛 Bug Reports

When reporting bugs, please include:
- Flutter version (`flutter --version`)
- Device information
- Steps to reproduce
- Expected vs actual behavior
- Screenshots or logs if applicable

## 💡 Feature Requests

For feature requests:
- Check existing issues first
- Provide clear use case
- Explain the benefit to users
- Include mockups if possible

## 📞 Getting Help

- Check existing issues and discussions
- Join our community discussions
- Contact maintainers for urgent issues

## 🎉 Recognition

Contributors will be recognized in:
- README contributors section
- Release notes for significant contributions
- GitHub contributors page

Thank you for contributing to ThinkGate POS! 🚀
