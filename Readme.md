# MCP Code Review Server

A secure, compliance-focused code review server built with FastAPI that provides automated code analysis and policy enforcement for Managed Compliance Platform (MCP) environments.

## 🏗️ Solution Overview

This MCP Code Review Server implements a secure, compliance-focused code review pipeline that bridges GitHub and AI-powered analysis while maintaining strict security controls.

### Architecture Components

1. **GitHub** — Source of truth for PRs and repository events
2. **MCP Server** — Middleware service that bridges GitHub and the LLM, enforcing security, sanitization, and policy checks
3. **MCP Client + LLM** — The "brain" that analyzes code diffs, style guides, and generates review feedback
4. **AI GitHub User** — Bot account posting the AI-generated review comments

### Security-First Design

This architecture ensures that the LLM never talks directly to GitHub, going through the MCP server which enforces security and compliance. The MCP Server acts as a secure middleware layer that:

- Validates and sanitizes all incoming requests
- Enforces policy compliance before processing
- Provides a controlled interface between GitHub and AI systems
- Maintains audit trails and security controls

```
GitHub → MCP Server → MCP Client + LLM → AI GitHub User
           ↓
    Security & Compliance
    Policy Enforcement
    Data Sanitization
```

📊 **[View Detailed Architecture Diagram](architecture-diagram.png)** - Visual representation of the system components and data flow

## ✨ Features

- **Automated Code Analysis**: Detects common code issues like print statements and TODO comments
- **Security Compliance**: Built-in sanitization and validation to prevent sensitive data exposure
- **Policy Enforcement**: Configurable rules to block non-compliant code submissions
- **RESTful API**: Clean FastAPI-based interface for easy integration
- **Docker Support**: Containerized deployment with security best practices
- **Structured Responses**: Typed responses with detailed review comments

## 🚀 Quick Start

### Prerequisites

- Python 3.11+
- Docker (optional)

### Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd code-review-with-mcp-server
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the server**
   ```bash
   uvicorn app.server:app --host 0.0.0.0 --port 8000 --reload
   ```

4. **Test the health endpoint**
   ```bash
   curl http://localhost:8000/health
   ```

### Docker Deployment

1. **Build the image**
   ```bash
   docker build -t mcp-code-review-server .
   ```

2. **Run the container**
   ```bash
   docker run -p 8000:8000 mcp-code-review-server
   ```

## 📚 API Reference

### Endpoints

#### `GET /health`
Health check endpoint.

**Response:**
```json
{
  "status": "ok"
}
```

#### `POST /review`
Submit code for review and analysis.

**Request Body:**
```json
{
  "repo": "org/repository-name",
  "pr_id": 123,
  "author": "developer@example.com",
  "file_path": "src/main.py",
  "code": "print('Hello, World!')",
  "metadata": {}
}
```

**Response:**
```json
{
  "repo": "org/repository-name",
  "pr_id": 123,
  "file_path": "src/main.py",
  "comments": [
    {
      "line": 1,
      "comment": "Avoid using 'print' in production code.",
      "severity": "WARNING"
    }
  ],
  "sanitized": false,
  "original_length": 25
}
```

### Data Models

#### CodeReviewRequest
- `repo` (string, required): Repository identifier
- `pr_id` (integer, optional): Pull request ID
- `author` (string, optional): Author username/email
- `file_path` (string, required): Path of the file being reviewed
- `code` (string, required): File contents or diff fragment
- `metadata` (object, optional): Additional metadata

#### CodeReviewResponse
- `repo` (string): Repository identifier
- `pr_id` (integer, optional): Pull request ID
- `file_path` (string): Path of the file being reviewed
- `comments` (array): List of review comments
- `sanitized` (boolean): Whether code was sanitized
- `original_length` (integer): Original code length

#### ReviewComment
- `line` (integer): Line number
- `comment` (string): Comment text
- `severity` (string): Severity level (INFO, WARNING, ERROR)

## 🔒 Security Features

### Code Sanitization
The server automatically sanitizes sensitive information from code before processing:

- **Email addresses**: Redacted as `[REDACTED_EMAIL]`
- **API keys and tokens**: Redacted as `[REDACTED_SECRET]`
- **AWS access keys**: Redacted as `[REDACTED_AWS_KEY]`
- **Long hex tokens**: Redacted as `[REDACTED_TOKEN]`
- **Lines with forbidden keywords**: Redacted as `[REDACTED_LINE]`

### Policy Validation
Requests are validated against security policies:

- **Forbidden keywords**: Blocks code containing sensitive terms
- **Size limits**: Prevents DoS attacks with 1MB payload limit
- **Pattern detection**: Identifies common secret patterns

### Forbidden Keywords
The following keywords trigger policy violations:
- `password`, `passwd`
- `secret`, `api_key`
- `private_key`, `confidential`

## 🛠️ Code Analysis Tools

### Built-in Analyzers

1. **Print Statement Detector**
   - Identifies `print()` statements in production code
   - Severity: WARNING

2. **TODO/FIXME Scanner**
   - Finds unresolved TODO and FIXME comments
   - Severity: INFO

### Extending Analysis

The `MCPTools` class provides a framework for adding custom analysis tools:

```python
class MCPTools:
    @staticmethod
    def custom_analyzer(code: str) -> List[ReviewComment]:
        # Your custom analysis logic here
        return comments
```

## 📁 Project Structure

```
mcp-server/
├── app/
│   ├── __init__.py          # Package initialization
│   ├── server.py            # FastAPI application and routes
│   ├── handlers.py          # Code analysis orchestration
│   ├── compliance.py        # Security and policy enforcement
│   └── models.py            # Pydantic data models
├── requirements.txt         # Python dependencies
├── Dockerfile              # Container configuration
└── README.md               # This file
```

## 🧪 Testing

Run the test suite:

```bash
pytest
```

## 🔧 Configuration

### Environment Variables
- `LOG_LEVEL`: Set logging level (default: INFO)
- `MAX_PAYLOAD_SIZE`: Maximum request size in bytes (default: 1,000,000)

### Customization
- Modify `compliance.py` to add custom validation rules
- Extend `handlers.py` to add new analysis tools
- Update `models.py` to modify request/response schemas

## 🚀 Production Deployment

### Security Considerations
- The Docker image runs as a non-root user (`mcpuser`)
- Multi-stage build minimizes attack surface
- Built-in payload size limits prevent DoS attacks

### Scaling
- Stateless design allows horizontal scaling
- Consider adding Redis for session management if needed
- Use a reverse proxy (nginx) for production deployments

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For issues and questions:
1. Check the [Issues](https://github.com/your-org/code-review-with-mcp-server/issues) page
2. Create a new issue with detailed information
3. Include logs and steps to reproduce

---

**Note**: This is an MVP implementation. For production use, consider adding:
- Authentication and authorization
- Rate limiting
- More sophisticated code analysis
- Integration with external security scanners
- Audit logging and monitoring