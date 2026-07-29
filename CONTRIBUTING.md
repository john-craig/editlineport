# Contributing to editline Port for z/OS

Thank you for your interest in contributing to the editline port for z/OS!

## Getting Started

1. Fork the repository
2. Clone your fork locally
3. Create a feature branch
4. Make your changes
5. Test your changes on z/OS
6. Submit a pull request

## Building and Testing

```bash
# Build the port
zopen build

# Run tests
zopen check

# Install locally
zopen install
```

## Reporting Issues

When reporting issues, please include:

- z/OS version and system details
- Build log output
- Steps to reproduce the issue
- Expected vs actual behavior

## Code Style

- Follow the existing code style in the buildenv file
- Use POSIX-compliant shell syntax
- Add comments for complex logic
- Test on actual z/OS systems when possible

## Pull Request Process

1. Update documentation if needed
2. Ensure all tests pass
3. Update the buildenv version if applicable
4. Provide a clear description of changes

## Questions?

Feel free to open an issue for questions or discussions.

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (BSD-style license).
