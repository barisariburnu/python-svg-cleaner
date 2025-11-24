# Python SVG Cleaner

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python Version](https://img.shields.io/badge/python-3.6%2B-blue.svg)](https://www.python.org/downloads/)
[![GitHub stars](https://img.shields.io/github/stars/barisariburnu/python-svg-cleaner.svg)](https://github.com/barisariburnu/python-svg-cleaner/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/barisariburnu/python-svg-cleaner.svg)](https://github.com/barisariburnu/python-svg-cleaner/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/barisariburnu/python-svg-cleaner/pulls)

A Python script to remove metadata information from SVG files. This is particularly useful when preparing vector graphics for sharing on platforms like Shutterstock, Adobe Stock, or other stock photography websites.

## Features

- 🧹 **Removes metadata** from SVG files (author, creation date, software info, etc.)
- 🔧 **Fixes unit issues** by removing incorrectly added "pt" units
- 📁 **Batch processing** - processes all SVG files in a directory
- ⚡ **Fast and efficient** using svgutils and scour
- 🛡️ **Error handling** - automatically removes problematic files

## Installation

1. Clone the repository:
```bash
git clone https://github.com/barisariburnu/python-svg-cleaner.git
cd python-svg-cleaner
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Basic Usage

Clean all SVG files in a directory:

```bash
python main.py /path/to/svg/directory
```

### Example

```bash
# Clean SVGs in the current directory
python main.py .

# Clean SVGs in a specific folder
python main.py ./my-svg-files
```

The script will:
1. Find all `.svg` files in the specified directory
2. Remove metadata from each file
3. Save the cleaned version (overwrites original)
4. Report which files were processed or had errors

## Requirements

- Python 3.6+
- svgutils ~= 0.3.4
- scour ~= 0.38.2

See [requirements.txt](requirements.txt) for full dependency list.

## How It Works

The cleaner performs two main operations:

1. **Remove "pt" units**: Uses regex to find and remove incorrectly added "pt" (points) units from numeric values
2. **Strip metadata**: Uses the scour library to remove all metadata tags from the SVG file

This results in smaller, cleaner SVG files ready for distribution.

## Why Clean SVG Metadata?

When sharing SVG files on stock platforms or in public projects, you may want to remove:

- Author information
- Creation/modification dates
- Software used to create the file
- Computer/system information
- Comments and descriptions
- Unnecessary XML namespaces

This protects your privacy and reduces file size.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

**Baris Ariburnu**

- GitHub: [@barisariburnu](https://github.com/barisariburnu)

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.

## Acknowledgments

- [svgutils](https://svgutils.readthedocs.io/) - SVG manipulation library
- [scour](https://github.com/scour-project/scour) - SVG optimizer

## Support

If you find this project helpful, please consider giving it a ⭐ on GitHub!

For bugs and feature requests, please [create an issue](https://github.com/barisariburnu/python-svg-cleaner/issues/new).