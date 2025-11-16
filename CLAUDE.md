# Anthropic Quickstarts Development Guide

This guide provides comprehensive development instructions for all projects in the Anthropic Quickstarts repository. Each project has specific setup, testing, and coding standards.

---

## Table of Contents

1. [Computer-Use Demo](#computer-use-demo)
2. [Customer Support Agent](#customer-support-agent)
3. [Financial Data Analyst](#financial-data-analyst)
4. [Agents](#agents)
5. [Repository-Wide Commands](#repository-wide-commands)

---

## Computer-Use Demo

A Python-based application demonstrating Claude's ability to control and interact with a desktop computer environment. This is the most complex and actively maintained project.

### Overview

- **Location**: `/computer-use-demo`
- **Language**: Python 3.11+
- **Framework**: Streamlit
- **Key Dependencies**: Anthropic SDK, Docker, OpenCV
- **Supported Models**: Claude 3.5 Sonnet, Claude 4
- **API Providers**: Anthropic, AWS Bedrock, Google Vertex AI

### Setup & Development

```bash
cd computer-use-demo

# Initial environment setup (installs uv, dependencies, pre-commit hooks)
./setup.sh

# Build Docker image
docker build . -t computer-use-demo:local

# Run container
docker run \
  -e ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY \
  -v $(pwd)/computer_use_demo:/home/computeruse/computer_use_demo/ \
  -v $HOME/.anthropic:/home/computeruse/.anthropic \
  -p 5900:5900 \
  -p 8501:8501 \
  -p 6080:6080 \
  -p 8080:8080 \
  -it computer-use-demo:local

# For Bedrock (requires AWS credentials)
docker run \
  -e AWS_ACCESS_KEY_ID=$AWS_ACCESS_KEY_ID \
  -e AWS_SECRET_ACCESS_KEY=$AWS_SECRET_ACCESS_KEY \
  -e AWS_REGION=$AWS_REGION \
  -v $(pwd)/computer_use_demo:/home/computeruse/computer_use_demo/ \
  -v $HOME/.anthropic:/home/computeruse/.anthropic \
  -p 8501:8501 \
  -it computer-use-demo:local

# For Vertex AI (requires Google Cloud credentials)
docker run \
  -e GOOGLE_APPLICATION_CREDENTIALS=/home/computeruse/.anthropic/vertex_key.json \
  -v $(pwd)/computer_use_demo:/home/computeruse/computer_use_demo/ \
  -v $HOME/.anthropic:/home/computeruse/.anthropic \
  -p 8501:8501 \
  -it computer-use-demo:local
```

### Access Points

After starting the container:
- **Streamlit UI**: http://localhost:8501
- **Combined UI**: http://localhost:8080
- **noVNC Desktop**: http://localhost:6080
- **VNC Direct**: localhost:5900

### Testing & Code Quality

```bash
# Linting & formatting
ruff check .                      # Check for linting issues
ruff format .                     # Auto-format code
ruff check . --fix               # Auto-fix issues

# Type checking
pyright                          # Run type checker

# Testing
pytest                           # Run all tests
pytest tests/path_to_test.py::test_name -v  # Run specific test
pytest -k "keyword" -v          # Run tests matching keyword
pytest --tb=short               # Show shorter tracebacks

# Pre-commit checks
pre-commit run --all-files      # Run all pre-commit hooks
```

### Project Structure

- `computer_use_demo/`
  - `loop.py` - Core agent loop managing Claude interactions
  - `streamlit.py` - Streamlit web interface
  - `tools/` - Tool implementations:
    - `computer.py` - Screenshot, click, drag, type operations
    - `bash.py` - Shell command execution
    - `edit.py` - File editing with str_replace_based_edit_tool
    - `run.py` - Script execution
    - `collection.py` - Tool grouping and organization
    - `groups.py` - Tool grouping utilities
  - `types.py` - Type definitions
  - `utils.py` - Utility functions
- `tests/` - Pytest test suite
- `image/` - Docker setup:
  - `Dockerfile` - Container configuration
  - `install_firefox.sh` - Firefox installation
  - `xvfb_startup.sh` - X server startup
- `.anthropic/` - User settings directory (created at runtime)

### Configuration

```bash
# Environment variables
ANTHROPIC_API_KEY=sk-...              # Anthropic API key
AWS_ACCESS_KEY_ID=...                 # AWS access key (for Bedrock)
AWS_SECRET_ACCESS_KEY=...             # AWS secret key (for Bedrock)
AWS_REGION=us-east-1                  # AWS region (default)
GOOGLE_APPLICATION_CREDENTIALS=...    # Path to Google Cloud service account

# Model selection (via UI)
# Available: Claude 3.5 Sonnet, Claude 4, Claude 3 Opus
```

### Code Style

- **Naming**: `snake_case` for functions/variables, `PascalCase` for classes
- **Imports**: Use isort with `combine-as-imports`
- **Error Handling**: Use custom `ToolError` exception for tool-related errors
- **Type Annotations**: Required for all function parameters and return types
- **Classes**: Use `@dataclass` decorator and abstract base classes where applicable
- **Docstrings**: Include docstrings for all public functions/classes

### Common Development Tasks

```bash
# Development workflow
./setup.sh                       # One-time setup
ruff check . --fix              # Format and fix issues
pyright                         # Check types
pytest                          # Run tests
docker build . -t computer-use-demo:local
docker run -e ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY ... -it computer-use-demo:local

# Debugging
# Check logs in .anthropic/debug directory
# Use Streamlit sidebar for debug output
# Monitor VNC connection on port 5900
```

---

## Customer Support Agent

A Next.js-based customer support chatbot that integrates Claude with AWS Bedrock Knowledge Bases for contextual retrieval-augmented generation (RAG).

### Overview

- **Location**: `/customer-support-agent`
- **Framework**: Next.js 14.2.5
- **Language**: TypeScript (strict mode)
- **UI Components**: shadcn/ui, Radix UI
- **Styling**: TailwindCSS
- **Backend Integration**: AWS Bedrock Knowledge Bases, Anthropic API

### Setup & Development

```bash
cd customer-support-agent

# Install dependencies
npm install

# Create environment file
cat > .env.local << EOF
ANTHROPIC_API_KEY=your_anthropic_api_key
BAWS_ACCESS_KEY_ID=your_aws_access_key
BAWS_SECRET_ACCESS_KEY=your_aws_secret_key
EOF

# Run dev server (full UI)
npm run dev

# Alternative UI layouts
npm run dev:left              # Left sidebar layout
npm run dev:right             # Right sidebar layout
npm run dev:chat              # Chat-only layout
```

### Access Points

- **Full UI**: http://localhost:3000
- **Left Sidebar**: http://localhost:3000 (when running dev:left)
- **Right Sidebar**: http://localhost:3000 (when running dev:right)
- **Chat Only**: http://localhost:3000 (when running dev:chat)

### Testing & Code Quality

```bash
npm run lint                   # Run ESLint
npm run build                  # Build for production
npm run dev                    # Development server

# Production build
npm run build
npm run start
```

### Project Structure

- `app/`
  - `api/chat/route.ts` - Claude API endpoint
  - `layout.tsx` - App layout
  - `page.tsx` - Home page
- `components/`
  - `ChatArea.tsx` - Main chat interface (supports multiple knowledge bases)
  - `LeftSidebar.tsx` - Conversation history and options
  - `RightSidebar.tsx` - Debug info and knowledge base sources
  - `TopNavBar.tsx` - Navigation and settings
  - `FullSourceModal.tsx` - Knowledge base source viewer
  - `ui/` - Reusable shadcn/ui components
- `lib/` - Utility functions
- `styles/` - Theme and global styles
- `public/` - Static assets

### Configuration

```bash
# Required environment variables in .env.local
ANTHROPIC_API_KEY=sk-...              # Anthropic API key
BAWS_ACCESS_KEY_ID=...                # AWS access key
BAWS_SECRET_ACCESS_KEY=...            # AWS secret access key

# Optional: AWS region (defaults to us-east-1)
AWS_REGION=us-east-1
```

### Knowledge Base Setup

1. Create a knowledge base in AWS Bedrock
2. Upload documents to S3
3. Index the knowledge base
4. Update knowledge base IDs in `ChatArea.tsx`:

```typescript
const knowledgeBases: KnowledgeBase[] = [
  { id: "your-kb-id", name: "KB Name" },
];
```

### Code Style

- **TypeScript**: Strict mode with proper interfaces
- **Components**: Function components with React hooks
- **State Management**: React hooks (useState, useEffect, useContext)
- **Formatting**: Follow ESLint Next.js configuration
- **UI Library**: Use shadcn/ui components for consistency

### Common Development Tasks

```bash
# Development workflow
npm install
npm run lint
npm run dev

# Create new component
npm run shadcn-ui -- add button     # Add shadcn component

# Build and test
npm run build
npm run start                       # Run production server

# Environment
# Note: BAWS prefix used to avoid AWS SDK auto-discovery of credentials
```

---

## Financial Data Analyst

A Next.js application that combines Claude's analytical capabilities with interactive Recharts visualizations for data analysis.

### Overview

- **Location**: `/financial-data-analyst`
- **Framework**: Next.js 14.2.15
- **Language**: TypeScript
- **Visualization**: Recharts
- **UI Components**: shadcn/ui, Radix UI
- **File Processing**: PDF.js
- **Styling**: TailwindCSS

### Setup & Development

```bash
cd financial-data-analyst

# Install dependencies
npm install

# Create environment file
cat > .env.local << EOF
ANTHROPIC_API_KEY=your_anthropic_api_key
EOF

# Run dev server
npm run dev
```

### Access Points

- **Development Server**: http://localhost:3000
- **Finance Analysis**: http://localhost:3000/finance

### Testing & Code Quality

```bash
npm run lint                   # Run ESLint
npm run build                  # Build for production
npm run dev                    # Development server
```

### Project Structure

- `app/`
  - `api/finance/route.ts` - Claude API integration
  - `finance/page.tsx` - Finance analysis interface
  - `page.tsx` - Home page
  - `layout.tsx` - App layout
- `components/`
  - `ChartRenderer.tsx` - Multi-type chart rendering
  - `FilePreview.tsx` - File upload and preview
  - `TopNavBar.tsx` - Navigation
  - `ui/` - Reusable shadcn/ui components
- `hooks/` - Custom React hooks
- `utils/` - Utility functions (PDF parsing, data formatting)
- `types/` - TypeScript type definitions
- `public/` - Static assets

### Supported File Types

- **Text**: `.txt`, `.md`, `.html`
- **Code**: `.py`, `.js`, `.ts`, `.json`
- **Data**: `.csv`, `.json`
- **Documents**: `.pdf` (text-based PDFs only)
- **Images**: `.png`, `.jpg`, `.jpeg`

### Supported Chart Types

- Line Charts (time series, trends)
- Bar Charts (comparisons)
- Multi-Bar Charts (multiple metrics)
- Area Charts (volume over time)
- Stacked Area Charts (component breakdowns)
- Pie Charts (distribution)

### Configuration

```bash
# Required environment variables in .env.local
ANTHROPIC_API_KEY=sk-...              # Anthropic API key

# Optional: Model selection (defaults to claude-3-5-sonnet-20241022)
```

### Code Style

- **TypeScript**: Strict mode with proper type definitions
- **Components**: Function components with type annotations
- **Visualization**: Recharts components
- **State Management**: React hooks (useState, useEffect, useCallback)
- **Data Processing**: Utility functions in utils/ directory

### Use Cases

While designed for financial analysis, the platform supports:
- Environmental data analysis (climate trends, pollution)
- Sports performance tracking (athlete metrics)
- Social media analytics (engagement trends)
- Educational progress tracking (student metrics)
- Health & fitness monitoring (health metrics)

### Common Development Tasks

```bash
# Development workflow
npm install
npm run lint
npm run dev

# Build and test
npm run build
npm run start                       # Run production server

# Creating visualizations
# Pass chart data to ChartRenderer.tsx component
# Claude automatically generates appropriate charts
```

---

## Agents

A minimal, educational reference implementation of LLM agents using the Anthropic API. Demonstrates building effective agents without relying on external agent frameworks.

### Overview

- **Location**: `/agents`
- **Language**: Python 3.8+
- **Core**: Anthropic SDK (~300 lines of code)
- **MCP Support**: Model Context Protocol for tool integration
- **Philosophy**: Reference implementation, not a production SDK

### Installation

```bash
cd agents

# Install dependencies
pip install anthropic mcp

# Or with uv (recommended)
uv sync
```

### Setup & Development

```bash
# Install dependencies
pip install -r requirements.txt

# Create environment file
export ANTHROPIC_API_KEY=your_api_key

# Run examples
python agent_demo.ipynb              # Run Jupyter notebook demo

# Run tests
pytest test_message_params.py -v
```

### Basic Usage

```python
from agents.agent import Agent
from agents.tools.think import ThinkTool
from agents.tools.web_search import WebSearchTool

# Create an agent
agent = Agent(
    name="Research Assistant",
    system="You are a helpful research assistant.",
    tools=[
        ThinkTool(),           # Internal reasoning
        WebSearchTool(),       # Web search via MCP
    ]
)

# Run the agent
response = agent.run("What are recent AI developments?")
print(response)
```

### Project Structure

- `agent.py` - Core agent implementation (~159 lines)
  - `ModelConfig` - Model parameters
  - `Agent` - Main agent class
  - `_agent_loop()` - Agent execution loop
  - Async/sync support
  - MCP server integration

- `tools/` - Tool implementations
  - `base.py` - Abstract tool base class
  - `think.py` - Internal reasoning tool
  - `web_search.py` - Web search via MCP
  - `code_execution.py` - Code execution
  - `file_tools.py` - File operations
  - `mcp_tool.py` - MCP tool wrapper
  - `calculator_mcp.py` - Calculator via MCP

- `utils/` - Utility modules
  - `tool_util.py` - Tool execution utilities
  - `history_util.py` - Message history management
  - `connections.py` - MCP server connections

- `agent_demo.ipynb` - Jupyter notebook with examples
  - Local calculator (MCP)
  - Brave web search (MCP)
  - Internal reasoning
  - Tool integration examples

- `test_message_params.py` - Message parameter tests

### Configuration

```bash
# Required environment variables
ANTHROPIC_API_KEY=sk-...              # Anthropic API key

# Optional: Model selection
# Default: claude-sonnet-4-20250514
```

### Code Style

- **Naming**: `snake_case` for functions/variables, `PascalCase` for classes
- **Type Annotations**: Include type hints for all functions
- **Docstrings**: Clear docstrings for public APIs
- **Simplicity**: Keep code readable and straightforward
- **Comments**: Explain key design decisions

### Key Concepts

1. **Agent Loop**: Simple message → tool → message cycle
2. **Tool Use**: Claude decides when to use tools
3. **Message History**: Maintains conversation context
4. **MCP Integration**: Connect to external tool servers
5. **Async Support**: Both sync and async execution patterns

### MCP Server Integration

```python
agent = Agent(
    name="Assistant",
    system="You are helpful.",
    tools=[ThinkTool()],
    mcp_servers=[
        {
            "type": "stdio",
            "command": "python",
            "args": ["-m", "mcp_server_example"],
        },
        {
            "type": "stdio",
            "command": "npx",
            "args": ["@brave/search-mcp-server"],
        },
    ]
)
```

### Common Development Tasks

```bash
# Development workflow
uv sync
python -m pytest
python agent_demo.ipynb

# Creating custom tools
# 1. Inherit from tools.base.Tool
# 2. Implement execute() method
# 3. Add to agent tools list

# Testing
pytest test_message_params.py -v
```

### Extending the Agent

The agent is deliberately minimal for customization:

1. **Custom Tools**: Extend `tools.base.Tool` class
2. **Different Models**: Modify `ModelConfig` defaults
3. **Custom Logic**: Modify `_agent_loop()` for specialized behavior
4. **Different Language**: Use this as reference for Python translation

---

## Repository-Wide Commands

### Environment Setup

```bash
# Repository-wide setup (from root directory)
# Most projects require:
export ANTHROPIC_API_KEY=your_api_key

# For AWS Bedrock projects
export AWS_ACCESS_KEY_ID=your_key
export AWS_SECRET_ACCESS_KEY=your_secret
export AWS_REGION=us-east-1

# For Google Vertex AI projects
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account-key.json
```

### Pre-commit Hooks

```bash
# Install pre-commit (from root or project directory)
pip install pre-commit
pre-commit install

# Run hooks manually
pre-commit run --all-files

# Skip hooks (not recommended)
git commit --no-verify
```

### CI/CD

The repository includes GitHub Actions workflows:
- **tests.yaml** - Runs linting and tests on PR
- **build.yaml** - Builds Docker images for computer-use-demo
- Automated testing on: Linux (Python 3.11), Node.js projects

### Git Workflow

```bash
# Standard workflow
git checkout -b feature/your-feature
# Make changes
git add .
git commit -m "Clear description of changes"
git push origin feature/your-feature

# For documentation branch
git checkout claude/add-project-documentation-01HTg72XfvF5eUxLY1uu1nsU
git push -u origin claude/add-project-documentation-01HTg72XfvF5eUxLY1uu1nsU
```

### Testing All Projects

```bash
# Computer-Use Demo (from that directory)
cd computer-use-demo
pytest
ruff check .
pyright

# Customer Support Agent
cd customer-support-agent
npm run lint
npm run build

# Financial Data Analyst
cd financial-data-analyst
npm run lint
npm run build

# Agents
cd agents
pytest
```

---

## Troubleshooting

### Computer-Use Demo

- **Docker not found**: Ensure Docker is installed and running
- **Port already in use**: Change port mapping in docker run command
- **API key errors**: Check ANTHROPIC_API_KEY is set correctly
- **Streamlit crashes**: Check `.anthropic/debug` directory for logs

### Customer Support Agent & Financial Data Analyst

- **npm install fails**: Try `npm cache clean --force && npm install`
- **Port 3000 in use**: Kill process with `lsof -i :3000` or use different port
- **API key errors**: Ensure .env.local is in root directory of project
- **AWS errors**: Verify AWS credentials and region are correct

### Agents

- **Import errors**: Install with `pip install -r requirements.txt` or `uv sync`
- **MCP server issues**: Ensure MCP servers are installed and accessible
- **API errors**: Check ANTHROPIC_API_KEY is set in environment

---

## Additional Resources

- [Anthropic API Documentation](https://docs.anthropic.com)
- [Claude Models](https://docs.anthropic.com/claude/reference/getting-started-with-the-api)
- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook)
- [MCP Documentation](https://modelcontextprotocol.io)

---

## Contributing

See individual project READMEs and the main repository CONTRIBUTING.md for contribution guidelines. All code should follow the style guides outlined in this document.
