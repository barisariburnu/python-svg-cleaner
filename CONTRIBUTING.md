# Contributing to Python SVG Cleaner

First off, thank you for considering contributing to Python SVG Cleaner! It's people like you that make this tool better for everyone.

## Code of Conduct

By participating in this project, you are expected to uphold our Code of Conduct: be respectful, constructive, and professional.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples** (sample SVG files if possible)
- **Describe the behavior you observed** and what you expected to see
- **Include your Python version** and operating system

**Submit bug reports here**: https://github.com/barisariburnu/python-svg-cleaner/issues/new

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, include:

- **Use a clear and descriptive title**
- **Provide a detailed description** of the suggested enhancement
- **Explain why this enhancement would be useful**
- **List any similar features** in other tools, if applicable

### Pull Requests

1. **Fork the repository** and create your branch from `main`:
   ```bash
   git checkout -b feature/amazing-feature
   ```

2. **Make your changes**:
   - Write clear, commented code
   - Follow the existing code style
   - Add docstrings to new functions
   - Update documentation as needed

3. **Test your changes**:
   - Test with various SVG files
   - Ensure no existing functionality is broken
   - Verify error handling works correctly

4. **Commit your changes**:
   ```bash
   git commit -m "Add amazing feature"
   ```
   
   Follow conventional commit format:
   - `feat:` for new features
   - `fix:` for bug fixes
   - `docs:` for documentation changes
   - `refactor:` for code refactoring
   - `test:` for adding tests
   - `chore:` for maintenance tasks

5. **Push to your fork**:
   ```bash
   git push origin feature/amazing-feature
   ```

6. **Open a Pull Request** on GitHub with:
   - A clear title and description
   - Reference to any related issues
   - Screenshots or examples if applicable

## Development Setup

1. Clone your fork:
   ```bash
   git clone https://github.com/YOUR-USERNAME/python-svg-cleaner.git
   cd python-svg-cleaner
   ```

2. Create a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Make your changes and test:
   ```bash
   python main.py path/to/test/svgs
   ```

## Style Guidelines

### Python Code Style

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) guidelines
- Use 4 spaces for indentation (no tabs)
- Maximum line length: 100 characters
- Use meaningful variable names
- Add docstrings to all functions (Google style preferred)

Example:
```python
def my_function(param1, param2):
    """Brief description of function.
    
    Longer description if needed.
    
    Args:
        param1 (str): Description of param1
        param2 (int): Description of param2
        
    Returns:
        bool: Description of return value
    """
    pass
```

### Documentation Style

- Use clear, concise language
- Include code examples where helpful
- Update README.md for user-facing changes
- Update CHANGELOG.md for all notable changes

## Questions?

Feel free to open an issue with the label `question` if you need help or clarification.

## Recognition

Contributors will be recognized in the project's README and release notes.

Thank you for contributing! 🎉
