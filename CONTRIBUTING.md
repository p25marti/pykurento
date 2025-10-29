# Contributing to Pykurento

Thank you for your interest in contributing to Pykurento! This document provides guidelines and instructions for contributing to the project.

## Table of Contents

- [About the Project](#about-the-project)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Setting Up Your Development Environment](#setting-up-your-development-environment)
  - [Running the Project Locally](#running-the-project-locally)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Code Style Guidelines](#code-style-guidelines)
- [Testing](#testing)
- [Submitting Changes](#submitting-changes)
- [Reporting Issues](#reporting-issues)
- [Getting Help](#getting-help)

## About the Project

Pykurento is a Python client library for [Kurento Media Server](http://www.kurento.org/docs/5.0.3/what_is_kurento.html), a WebRTC media server. It uses the [websocket-client](https://github.com/liris/websocket-client) library for its transport layer and provides an async/await interface for interacting with Kurento Media Server.

**Key Features:**
- Async/await support for non-blocking operations
- WebSocket-based communication with Kurento Media Server
- Support for WebRTC endpoints and media pipelines
- Example implementations using Tornado web framework

**Note:** This project is no longer actively maintained by the original developers, but contributions from the community are still welcome!

## Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.7+** - The project uses async/await syntax
- **pip** - Python package installer
- **git** - Version control system
- **Kurento Media Server (KMS)** - Required for running examples and testing
  - You can install KMS locally following the [official documentation](https://doc-kurento.readthedocs.io/en/latest/user/installation.html)
  - Or use a remote KMS instance accessible via SSH tunnel

### Setting Up Your Development Environment

Follow these steps to set up the project locally:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/minervaproject/pykurento.git
   cd pykurento
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install the package in development mode:**
   ```bash
   pip install -e .
   ```

4. **Install development dependencies:**
   ```bash
   pip install -r examples/requirements.txt
   ```

   This will install:
   - `tornado==6.0.3` - Web framework for the examples
   - `websockets==8.0.2` - WebSocket support
   - `websocket-client>=0.21.0` - Core dependency (via setup.py)

### Running the Project Locally

#### Setting Up Kurento Media Server

The examples assume your KMS is accessible at `ws://localhost:8888/kurento`.

**Option 1: Local KMS Installation**
If you have KMS installed locally, ensure it's running:
```bash
# Start KMS (command may vary based on installation method)
sudo systemctl start kurento-media-server
```

**Option 2: SSH Tunnel to Remote KMS**
If you have KMS running on a remote server, create an SSH tunnel:
```bash
ssh -nNT -i <identity_file> -L 8888:localhost:8888 <user>@<server_address>
```

Replace:
- `<identity_file>` - Path to your SSH private key
- `<user>` - Your SSH username
- `<server_address>` - The address of your KMS server

#### Running the Examples

1. **Make sure you're in the project root directory:**
   ```bash
   cd /path/to/pykurento
   ```

2. **Run the example application:**
   ```bash
   python examples/app.py
   ```

   Or specify a custom port:
   ```bash
   PORT=8080 python examples/app.py
   ```

   **Note:** The current app.py includes hardcoded SSL certificate paths that you may need to modify or comment out for local development.

3. **Access the examples in your browser:**
   - Main page: http://localhost:8090/
   - Hello World example: http://localhost:8090/helloworld
   - One-to-One example: http://localhost:8090/one2one

#### Quick Test Without KMS

To verify your environment setup without a running KMS:

```python
# test_import.py
try:
    from OwlKurentoClient import KurentoClient, media
    print("✓ Successfully imported OwlKurentoClient")
    print("✓ Environment setup is correct")
except ImportError as e:
    print(f"✗ Import failed: {e}")
```

Run with: `python test_import.py`

## Project Structure

```
pykurento/
├── OwlKurentoClient/        # Main package source code
│   ├── __init__.py          # Package initialization
│   ├── client.py            # KurentoClient class
│   ├── media.py             # Media elements (Pipeline, WebRtcEndpoint, etc.)
│   └── transport.py         # WebSocket transport layer
├── examples/                # Example applications
│   ├── app.py              # Main Tornado application
│   ├── helloworld/         # Hello World example (loopback)
│   ├── one2one/            # One-to-one video call example
│   ├── static/             # Static assets (JS, CSS)
│   ├── views/              # HTML templates
│   └── requirements.txt    # Example dependencies
├── setup.py                # Package installation configuration
├── setup.cfg               # Package metadata
├── README.md               # Project overview
├── CONTRIBUTING.md         # This file
└── LICENSE                 # LGPL 2.1 license
```

### Key Components

- **KurentoClient**: Main client class for connecting to Kurento Media Server
- **MediaPipeline**: Container for media elements
- **WebRtcEndpoint**: WebRTC endpoint for sending/receiving audio/video
- **AsyncTransport**: WebSocket transport implementation

## Development Workflow

### Making Changes

1. **Create a new branch for your feature or bugfix:**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bugfix-name
   ```

2. **Make your changes:**
   - Follow the existing code style
   - Add docstrings to new functions/classes
   - Update documentation if needed

3. **Test your changes:**
   - Run the examples to ensure they still work
   - Test with a real Kurento Media Server
   - Verify imports and basic functionality

4. **Commit your changes:**
   ```bash
   git add .
   git commit -m "Brief description of your changes"
   ```

5. **Push your branch:**
   ```bash
   git push origin feature/your-feature-name
   ```

### Modifying the Core Library

When modifying files in `OwlKurentoClient/`:

1. Test changes by running in development mode (already set up with `pip install -e .`)
2. Ensure async/await patterns are used correctly
3. Maintain backward compatibility when possible
4. Update examples if the API changes

### Adding New Examples

To add a new example:

1. Create a new directory under `examples/`
2. Add handler classes following the pattern in `helloworld/` or `one2one/`
3. Create corresponding HTML views in `examples/views/`
4. Register handlers in `examples/app.py`
5. Update this documentation

## Code Style Guidelines

- **Python Version**: Write code compatible with Python 3.7+
- **Async/Await**: Use async/await for asynchronous operations
- **Naming Conventions**:
  - Classes: `PascalCase`
  - Functions/methods: `snake_case`
  - Constants: `UPPER_SNAKE_CASE`
- **Imports**: Group imports in the following order:
  1. Standard library imports
  2. Third-party imports
  3. Local application imports
- **Documentation**: Add docstrings to public methods and classes
- **Line Length**: Keep lines under 100 characters when reasonable

### Example Code Style

```python
import asyncio
from typing import Optional

from OwlKurentoClient import KurentoClient, media


class MyHandler:
    """Handler for custom media processing.
    
    Args:
        kurento_url: WebSocket URL for Kurento Media Server
    """
    
    async def process_offer(self, sdp_offer: str) -> str:
        """Process an SDP offer and return an answer.
        
        Args:
            sdp_offer: SDP offer from client
            
        Returns:
            SDP answer from Kurento
        """
        client = await KurentoClient.build(self.kurento_url)
        pipeline = await client.create_pipeline()
        endpoint = await media.WebRtcEndpoint.build(pipeline)
        answer = await endpoint.process_offer(sdp_offer)
        return answer
```

## Testing

Currently, the project doesn't have a formal test suite. Testing is done manually using the examples.

### Manual Testing Checklist

When making changes, test the following:

- [ ] Package imports successfully
- [ ] Connection to KMS establishes correctly
- [ ] Pipeline creation works
- [ ] WebRTC endpoints can be created
- [ ] SDP offer/answer exchange works
- [ ] Hello World example runs without errors
- [ ] One-to-One example runs without errors
- [ ] WebSocket connections are stable
- [ ] Cleanup/disposal of resources works properly

### Future Testing Improvements

Contributions to add automated testing would be valuable:

- Unit tests for core components
- Integration tests with a test KMS instance
- Mock-based tests for transport layer
- CI/CD pipeline configuration

## Submitting Changes

### Pull Request Process

1. **Ensure your code follows the style guidelines**
2. **Update documentation** if you've changed APIs or added features
3. **Create a Pull Request** with a clear title and description:
   - Describe what changes you've made
   - Explain why these changes are needed
   - Reference any related issues
   - Include testing steps if applicable

4. **Wait for review** - Maintainers or community members will review your PR

### Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Code refactoring

## Testing
Describe how you tested your changes

## Checklist
- [ ] Code follows project style guidelines
- [ ] Documentation updated
- [ ] Examples still work
- [ ] No breaking changes (or properly documented)
```

## Reporting Issues

### Bug Reports

When reporting bugs, please include:

1. **Description**: Clear description of the bug
2. **Steps to Reproduce**: Detailed steps to reproduce the issue
3. **Expected Behavior**: What you expected to happen
4. **Actual Behavior**: What actually happened
5. **Environment**:
   - Python version
   - Operating system
   - Kurento Media Server version
   - Pykurento version/commit
6. **Logs**: Relevant error messages or logs

### Feature Requests

When requesting features:

1. Describe the feature and its use case
2. Explain why it would be valuable
3. Provide examples of how it might work
4. Consider implementation complexity

## Getting Help

- **Documentation**: Check the [README.md](README.md) for basic usage
- **Issues**: Search existing issues for similar problems
- **Kurento Documentation**: Consult the [official Kurento docs](https://doc-kurento.readthedocs.io/)
- **Code Examples**: Look at the `examples/` directory for usage patterns

## License

By contributing to Pykurento, you agree that your contributions will be licensed under the LGPL 2.1 License, the same license as the project. See the [LICENSE](LICENSE) file for details.

## Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inclusive environment. Please:

- Be respectful and considerate
- Be collaborative and constructive
- Accept constructive criticism gracefully
- Focus on what's best for the community
- Show empathy toward others

### Unacceptable Behavior

- Harassment or discriminatory language
- Personal attacks or trolling
- Publishing others' private information
- Any conduct inappropriate in a professional setting

---

Thank you for contributing to Pykurento! Your efforts help improve WebRTC communication tools for everyone.
