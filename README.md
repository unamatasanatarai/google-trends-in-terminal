# Google Trends in Terminal

![Shell](https://img.shields.io/badge/shell-bash-4EAA25.svg?style=flat-square&logo=gnu-bash&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)
![curl](https://img.shields.io/badge/dependency-curl-073551.svg?style=flat-square)
![xq](https://img.shields.io/badge/dependency-xq-0052CC.svg?style=flat-square)
![jq](https://img.shields.io/badge/dependency-jq-1F9654.svg?style=flat-square)
![Platform](https://img.shields.io/badge/platform-linux%20%7C%20macos-lightgrey.svg?style=flat-square)

A lightweight command-line utility to monitor Google Trends directly from your terminal. By fetching localized RSS feeds and parsing the raw XML into formatted JSON, the utility provides an immediate, clean overview of trending search terms, approximate traffic volumes, and relevant news headlines.

## Features

- **Real-Time Trends**: Fetches current Google Trends RSS data for immediate CLI visibility.
- **Traffic Estimates**: Displays approximate search volume traffic metrics for each topic.
- **News Item Summary**: Aggregates and prints top news headlines associated with each trending topic.
- **Dependency Checks**: Confirms that required CLI tools are installed before execution.
- **Structured Parsing**: Uses clean streaming pipeline transforms to format feed payloads.

## Tech Stack

- **Shell**: Bash (GNU Bourne Again SHell)
- **Networking**: `curl` for feed retrieval
- **Parsers**: `xq` (XML-to-JSON serialization) and `jq` (JSON stream formatting)

## Project Structure

```text
google-trends-in-terminal/
├── LICENSE      MIT License terms
└── trends       Executable Bash script containing the core fetching and formatting pipeline
```

## Installation

Ensure that `curl`, `xq` (the command-line XML/HTML query tool by [sibprogrammer/xq](https://github.com/sibprogrammer/xq)), and `jq` are installed on your system.

### Install Dependencies

#### On macOS
```bash
brew install jq xq
```

#### On Debian/Ubuntu
```bash
sudo apt-get update
sudo apt-get install -y jq curl xq
```

#### Via Go Toolchain
```bash
go install github.com/sibprogrammer/xq@latest
```

### Setup Execution Permissions

Clone the repository and set the script permissions:

```bash
chmod +x trends
```

## Usage

Run the `trends` script directly from the root of the workspace:

```bash
# Display help and usage information
./trends --help

# Fetch and display default trends (Poland)
./trends

# Fetch and display trends for specific countries using their two-letter country codes
./trends US
./trends PL
./trends DE
./trends FR
```

## License

This project is licensed under the terms of the MIT License. See [LICENSE](LICENSE) for more details.
