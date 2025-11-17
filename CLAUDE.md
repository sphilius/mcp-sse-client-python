# CLAUDE.md - AI Assistant Guide for MCP SSE Client Python

**Last Updated:** 2025-11-17
**Project:** MCP SSE Client Python
**Version:** 0.1.0
**Purpose:** Guide AI assistants working on this codebase

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Codebase Structure](#2-codebase-structure)
3. [Development Workflows](#3-development-workflows)
4. [Coding Conventions](#4-coding-conventions)
5. [Testing Guidelines](#5-testing-guidelines)
6. [Git & Branching Strategy](#6-git--branching-strategy)
7. [Common Tasks](#7-common-tasks)
8. [Architecture Patterns](#8-architecture-patterns)
9. [Troubleshooting](#9-troubleshooting)
10. [AI Assistant Best Practices](#10-ai-assistant-best-practices)

---

## 1. Project Overview

### What This Project Does

The **MCP SSE Client Python** is a Python library that enables communication with Model Context Protocol (MCP) endpoints using Server-Sent Events (SSE). It provides:

- **Direct MCP Integration**: Connect to MCP servers to list and invoke tools
- **LLM Bridge Framework**: Allow AI models to intelligently select and use MCP tools
- **Multi-Provider Support**: Work with OpenAI, Anthropic, and Ollama
- **Interactive Testing**: CLI and Streamlit web UI for tool testing

### Technology Stack

- **Language:** Python 3.8+
- **Async Framework:** asyncio
- **MCP Protocol:** `mcp` library (>=0.1.0)
- **Data Validation:** Pydantic 2.0+
- **LLM APIs:** OpenAI, Anthropic, Ollama clients
- **Testing:** pytest with pytest-asyncio
- **Code Quality:** pylint, black
- **UI:** Streamlit (for web app)

### Key Design Principles

1. **Async-First:** All I/O operations are asynchronous
2. **Resilience:** Automatic retry with exponential backoff
3. **Extensibility:** Plugin architecture for LLM providers
4. **Type Safety:** Pydantic models and type hints throughout
5. **Clear Errors:** Custom exception hierarchy with detailed messages

---

## 2. Codebase Structure

### Directory Layout

```
mcp-sse-client-python/
│
├── mcp_sse_client/                 # Main package
│   ├── __init__.py                 # Package exports (MCPClient, bridges, exceptions)
│   ├── client.py                   # Core MCPClient implementation
│   ├── format_converters.py        # LLM tool format converters
│   │
│   ├── llm_bridge/                 # LLM integration layer
│   │   ├── __init__.py             # Bridge exports
│   │   ├── base.py                 # Abstract LLMBridge base class
│   │   ├── models.py               # Model configurations per provider
│   │   ├── openai_bridge.py        # OpenAI/GPT implementation
│   │   ├── anthropic_bridge.py     # Anthropic/Claude implementation
│   │   └── ollama_bridge.py        # Ollama local model implementation
│   │
│   └── examples/                   # Usage examples
│       ├── usage_example.py        # Basic MCP client usage
│       └── llm_example.py          # Full CLI with LLM integration
│
├── mcp-streamlit-app/              # Streamlit web application
│   ├── app.py                      # Main Streamlit app (large, 31KB)
│   ├── run.sh                      # Launch script
│   ├── requirements.txt            # App-specific dependencies
│   └── README.md                   # App documentation
│
├── tests/                          # Test suite
│   ├── __init__.py
│   └── test_client.py              # MCPClient unit tests
│
├── Configuration Files
│   ├── setup.py                    # Package setup and metadata
│   ├── requirements.txt            # Core dependencies
│   ├── pytest.ini                  # Pytest configuration
│   ├── Makefile                    # Build automation
│   └── .gitignore                  # Git ignore patterns
│
└── Documentation
    ├── README.md                   # Main user documentation
    ├── DEVELOPMENT.md              # Development guide
    ├── ENHANCEMENTS_SUMMARY.md     # Feature enhancements
    ├── UPDATES.md                  # Project status report
    ├── CLAUDE.md                   # This file
    └── LICENSE                     # MIT License
```

### Module Responsibilities

#### `client.py` - Core MCP Client
**Primary Purpose:** SSE-based MCP endpoint communication

**Key Classes:**
- `MCPClient`: Main client class
  - `__init__(endpoint, timeout=30.0, max_retries=3)`
  - `async list_tools() -> List[ToolDef]`
  - `async invoke_tool(tool_name, kwargs) -> ToolInvocationResult`
  - `async check_connection() -> bool`
  - `get_endpoint_info() -> Dict[str, Any]`

- `ToolDef`: Tool definition data class
  - Properties: name, description, parameters, metadata, identifier

- `ToolParameter`: Parameter definition data class
  - Properties: name, parameter_type, description, required, default

- `ToolInvocationResult`: Tool execution result
  - Properties: content (str), error_code (int)

**Exception Classes:**
- `MCPConnectionError`: Connection failures
- `MCPTimeoutError`: Timeout exceeded

**Internal Methods:**
- `_execute_with_retry()`: Retry logic with exponential backoff
- `_safe_sse_operation()`: Safe SSE stream handling

#### `format_converters.py` - LLM Format Conversion
**Primary Purpose:** Convert MCP tools to LLM-specific schemas

**Key Functions:**
- `to_openai_format(tool: ToolDef) -> Dict`: Convert to OpenAI function calling format
- `to_anthropic_format(tool: ToolDef) -> Dict`: Convert to Anthropic tool format

**Type Mapping:**
```python
{
    "string": "string",
    "number": "number",
    "integer": "integer",
    "boolean": "boolean",
    "object": "object",
    "array": "array"
}
```

#### `llm_bridge/base.py` - Abstract Bridge
**Primary Purpose:** Define standard interface for LLM integrations

**Abstract Class:**
- `LLMBridge`: Base class for all LLM providers
  - Abstract methods: `format_tools()`, `submit_query()`, `parse_tool_call()`
  - Implemented method: `process_query()` (orchestrates full workflow)

**Standard Workflow:**
1. Fetch tools from MCP client
2. Format tools for specific LLM
3. Submit query to LLM
4. Parse LLM response for tool calls
5. Execute tool via MCP client
6. Return results

#### `llm_bridge/openai_bridge.py` - OpenAI Integration
**Supported Models:**
- gpt-4o (default)
- gpt-4-turbo, gpt-4, gpt-3.5-turbo
- o1-preview, o1-mini

**Key Methods:**
- `format_tools()`: Formats using OpenAI function calling schema
- `submit_query()`: Uses OpenAI Chat Completions API
- `parse_tool_call()`: Extracts function_call from response

#### `llm_bridge/anthropic_bridge.py` - Anthropic Integration
**Supported Models:**
- claude-3-5-sonnet-20250501 (default)
- claude-3-opus-20240229
- claude-3-sonnet-20240229
- claude-3-haiku-20240307

**Key Methods:**
- `format_tools()`: Formats using Anthropic tool_use schema
- `submit_query()`: Uses Anthropic Messages API
- `parse_tool_call()`: Extracts tool_use blocks from response

#### `llm_bridge/ollama_bridge.py` - Ollama Integration
**Supported Models:**
- llama3 (default)
- mistral
- Any locally installed Ollama model

**Special Features:**
- Model existence checking
- Async client support
- Connection verification
- Multiple response format handling

#### `examples/llm_example.py` - CLI Tool
**Purpose:** Comprehensive CLI for testing LLM + MCP integration

**Features:**
- Provider selection (openai/anthropic/ollama)
- Model selection per provider
- Interactive mode for multiple queries
- Detailed output formatting
- API key management

**Usage:**
```bash
python -m mcp_sse_client.examples.llm_example \
  --provider openai \
  --endpoint http://localhost:8000/sse \
  --openai-key $OPENAI_API_KEY
```

#### `mcp-streamlit-app/app.py` - Web UI
**Purpose:** Interactive web interface for testing

**Features:**
- Three chat modes: Auto, Chat, Tools
- Multi-provider support
- Real-time tool discovery
- Conversation history
- API key configuration
- Connection status monitoring

**Note:** Large file (31KB) - consider refactoring into modules

---

## 3. Development Workflows

### Setting Up Development Environment

```bash
# Clone repository
git clone https://github.com/zanetworker/mcp-sse-client-python.git
cd mcp-sse-client-python

# Install in development mode
make dev

# Or manually:
pip install -e .
pip install pytest pytest-asyncio pylint black
```

### Common Development Tasks

#### Running Tests
```bash
# Run all tests
make test

# Run specific test file
pytest tests/test_client.py -v

# Run with coverage
pytest --cov=mcp_sse_client tests/
```

#### Code Quality
```bash
# Format code
make format

# Run linting
make lint

# Manual formatting
black mcp_sse_client/
pylint mcp_sse_client/
```

#### Building Package
```bash
# Build distribution
make build

# Clean build artifacts
make clean
```

#### Running Examples
```bash
# Basic client example
python -m mcp_sse_client.examples.usage_example

# LLM integration example
python -m mcp_sse_client.examples.llm_example --provider openai

# Streamlit app
cd mcp-streamlit-app
streamlit run app.py
```

### Adding a New Feature

**Standard Process:**
1. Create feature branch: `git checkout -b feature/your-feature`
2. Write tests first (TDD approach recommended)
3. Implement feature
4. Run tests: `make test`
5. Format code: `make format`
6. Run linting: `make lint`
7. Update documentation
8. Commit with descriptive message
9. Create pull request

---

## 4. Coding Conventions

### Python Style Guide

**Follow PEP 8 with these specifics:**

#### Formatting
- **Line Length:** 100 characters (relaxed from PEP 8's 79)
- **Indentation:** 4 spaces (no tabs)
- **Quotes:** Double quotes for strings (configured in Black)
- **Imports:** Standard library → third party → local (separated by blank lines)

#### Naming Conventions
- **Classes:** PascalCase (e.g., `MCPClient`, `ToolDef`)
- **Functions/Methods:** snake_case (e.g., `list_tools`, `invoke_tool`)
- **Constants:** UPPER_SNAKE_CASE (e.g., `DEFAULT_TIMEOUT`)
- **Private Methods:** Prefix with `_` (e.g., `_execute_with_retry`)
- **Protected Attributes:** Prefix with `_` (e.g., `_session`)

#### Type Hints
**ALWAYS use type hints for:**
- All public methods and functions
- Method parameters
- Return values

**Example:**
```python
async def invoke_tool(
    self,
    tool_name: str,
    kwargs: Dict[str, Any]
) -> ToolInvocationResult:
    """Invoke a tool with parameters."""
    ...
```

#### Docstrings
**Use Google-style docstrings:**

```python
def example_function(param1: str, param2: int) -> bool:
    """Brief description of function.

    Longer description if needed, explaining the purpose,
    behavior, and any important notes.

    Args:
        param1: Description of param1
        param2: Description of param2

    Returns:
        Description of return value

    Raises:
        MCPConnectionError: When connection fails
        MCPTimeoutError: When operation times out
    """
    ...
```

### Async/Await Patterns

#### Always Use Async for I/O
```python
# Good: Async for network operations
async def list_tools(self) -> List[ToolDef]:
    async with self._session as session:
        ...

# Bad: Blocking I/O
def list_tools(self) -> List[ToolDef]:
    response = requests.get(self.endpoint)  # Blocking!
```

#### Proper Task Cleanup
```python
# Good: Proper cleanup
try:
    async with asyncio.timeout(self.timeout):
        ...
except asyncio.TimeoutError:
    # Clean up resources
    raise MCPTimeoutError(...)

# Bad: Leaked tasks
asyncio.create_task(some_operation())  # May leak if not awaited
```

### Error Handling Patterns

#### Use Custom Exceptions
```python
# Good: Specific exceptions
try:
    tools = await client.list_tools()
except MCPConnectionError as e:
    logger.error(f"Connection failed: {e}")
except MCPTimeoutError as e:
    logger.error(f"Timeout: {e}")

# Bad: Catching generic exceptions
try:
    tools = await client.list_tools()
except Exception as e:  # Too broad
    print(f"Error: {e}")
```

#### Always Include Context
```python
# Good: Detailed error messages
raise MCPConnectionError(
    f"Failed to connect to {self.endpoint} after {self.max_retries} attempts"
)

# Bad: Vague errors
raise MCPConnectionError("Connection failed")
```

### Logging Best Practices

```python
# Good: Structured logging with context
logger.info(f"Connecting to MCP endpoint: {self.endpoint}")
logger.debug(f"Using timeout: {self.timeout}s, retries: {self.max_retries}")
logger.error(f"Connection failed: {error}", exc_info=True)

# Bad: Print statements
print("Connecting...")  # Don't use print in library code
```

---

## 5. Testing Guidelines

### Testing Strategy

**Current Coverage:** ~30% (needs improvement)
**Target Coverage:** >80%

#### Test Structure
```
tests/
├── __init__.py
├── test_client.py              # MCPClient tests
├── test_format_converters.py   # TODO: Format converter tests
├── test_openai_bridge.py       # TODO: OpenAI bridge tests
├── test_anthropic_bridge.py    # TODO: Anthropic bridge tests
└── test_ollama_bridge.py       # TODO: Ollama bridge tests
```

### Writing Unit Tests

#### Use pytest and AsyncMock
```python
import pytest
from unittest.mock import AsyncMock, MagicMock, patch
from mcp_sse_client import MCPClient

@pytest.mark.asyncio
async def test_list_tools():
    """Test tool listing functionality."""
    # Arrange
    mock_session = AsyncMock()
    mock_tools = [...]

    # Act
    with patch('mcp_sse_client.client.sse_client') as mock_sse:
        mock_sse.return_value.__aenter__.return_value = mock_session
        client = MCPClient("http://localhost:8000/sse")
        tools = await client.list_tools()

    # Assert
    assert len(tools) == expected_count
    assert tools[0].name == expected_name
```

#### Test Error Conditions
```python
@pytest.mark.asyncio
async def test_connection_error():
    """Test that connection errors are properly raised."""
    client = MCPClient("http://localhost:8000/sse", max_retries=1)

    with patch('mcp_sse_client.client.sse_client') as mock_sse:
        mock_sse.side_effect = Exception("Connection refused")

        with pytest.raises(MCPConnectionError):
            await client.list_tools()
```

#### Test Happy Paths and Edge Cases
- ✅ Test successful operations
- ✅ Test error conditions
- ✅ Test timeout scenarios
- ✅ Test retry logic
- ✅ Test parameter validation
- ✅ Test boundary conditions

### Integration Tests

**TODO: Add integration tests**
```python
# Example structure for integration tests
@pytest.mark.integration
@pytest.mark.asyncio
async def test_real_mcp_server():
    """Test against a real MCP server (requires server running)."""
    client = MCPClient("http://localhost:8000/sse")
    tools = await client.list_tools()
    assert len(tools) > 0
```

---

## 6. Git & Branching Strategy

### Branch Naming Conventions

- `main`: Stable release branch
- `develop`: Integration branch (not currently used)
- `feature/*`: New features (e.g., `feature/add-caching`)
- `fix/*`: Bug fixes (e.g., `fix/timeout-error`)
- `refactor/*`: Code refactoring (e.g., `refactor/simplify-client`)
- `docs/*`: Documentation only (e.g., `docs/update-readme`)
- `test/*`: Test additions (e.g., `test/add-bridge-tests`)
- `claude/*`: AI-generated branches (e.g., `claude/document-repo-status-01DFzz7es4SXSCPGRzF4xWYH`)

### Commit Message Format

**Use conventional commits:**

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code refactoring
- `docs`: Documentation changes
- `test`: Test additions/changes
- `chore`: Build/maintenance tasks
- `perf`: Performance improvements

**Examples:**
```
feat(bridges): add Google PaLM support

Implement GoogleBridge class following the LLMBridge interface.
Supports PaLM 2 models with proper tool formatting.

Closes #42
```

```
fix(client): handle connection timeouts gracefully

Add proper timeout handling in _safe_sse_operation to prevent
hanging connections. Raises MCPTimeoutError after configured timeout.

Fixes #38
```

```
refactor(streamlit): split app.py into multiple modules

Break down 31KB app.py into smaller, maintainable modules:
- ui_components.py: UI rendering
- session_manager.py: Session state handling
- llm_handler.py: LLM interaction logic
```

### Pull Request Guidelines

**PR Title:** Same format as commit messages

**PR Description Template:**
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Refactoring
- [ ] Documentation
- [ ] Tests

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests pass locally
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
```

---

## 7. Common Tasks

### Task: Add a New LLM Provider

**Steps:**

1. **Create Bridge File**
```bash
touch mcp_sse_client/llm_bridge/newprovider_bridge.py
```

2. **Implement Bridge Class**
```python
from .base import LLMBridge
from typing import Dict, Any, List

class NewProviderBridge(LLMBridge):
    """Bridge for NewProvider LLM integration."""

    def __init__(self, mcp_client, api_key: str, model: str = "default-model"):
        super().__init__(mcp_client)
        self.api_key = api_key
        self.model = model
        # Initialize provider client
        self.client = NewProviderClient(api_key=api_key)

    def format_tools(self, tools: List) -> List[Dict[str, Any]]:
        """Format tools for NewProvider."""
        # Convert MCP tools to provider-specific format
        return [self._convert_tool(tool) for tool in tools]

    async def submit_query(self, query: str, tools: List[Dict]) -> Dict[str, Any]:
        """Submit query to NewProvider."""
        response = await self.client.chat(
            model=self.model,
            messages=[{"role": "user", "content": query}],
            tools=tools
        )
        return response

    def parse_tool_call(self, response: Dict[str, Any]) -> Dict[str, Any]:
        """Parse tool call from NewProvider response."""
        # Extract tool name and parameters
        return {
            "name": response["tool"]["name"],
            "parameters": response["tool"]["arguments"]
        }
```

3. **Add to Models Configuration**
```python
# In llm_bridge/models.py
NEWPROVIDER_MODELS = {
    "model-1": "newprovider-model-1",
    "model-2": "newprovider-model-2",
}
```

4. **Export Bridge**
```python
# In llm_bridge/__init__.py
from .newprovider_bridge import NewProviderBridge

__all__ = [
    "LLMBridge",
    "OpenAIBridge",
    "AnthropicBridge",
    "OllamaBridge",
    "NewProviderBridge",  # Add here
]
```

5. **Add Tests**
```python
# tests/test_newprovider_bridge.py
import pytest
from mcp_sse_client.llm_bridge import NewProviderBridge

@pytest.mark.asyncio
async def test_newprovider_query():
    # Test implementation
    pass
```

6. **Update Documentation**
- Add to README.md under "Supported LLM Providers"
- Add usage example
- Update API reference

### Task: Add a New Test

**For Client Tests:**
```python
# tests/test_client.py

@pytest.mark.asyncio
async def test_new_feature():
    """Test description."""
    # Arrange
    client = MCPClient("http://localhost:8000/sse")
    mock_data = {...}

    # Act
    with patch('mcp_sse_client.client.sse_client') as mock_sse:
        mock_sse.return_value.__aenter__.return_value = AsyncMock()
        result = await client.new_method()

    # Assert
    assert result == expected_value
```

**For Bridge Tests:**
```python
# tests/test_openai_bridge.py

@pytest.mark.asyncio
async def test_tool_formatting():
    """Test that tools are correctly formatted for OpenAI."""
    # Arrange
    client = AsyncMock()
    bridge = OpenAIBridge(client, api_key="test-key")
    tool = ToolDef(name="test", description="Test tool", parameters=[])

    # Act
    formatted = bridge.format_tools([tool])

    # Assert
    assert formatted[0]["type"] == "function"
    assert "name" in formatted[0]["function"]
```

### Task: Update Documentation

**For API Changes:**
1. Update docstrings in code
2. Update README.md API Reference section
3. Update DEVELOPMENT.md if workflow changes
4. Update this CLAUDE.md if architecture changes

**For New Features:**
1. Add to README.md features list
2. Add usage example
3. Update Quick Start if needed
4. Add to ENHANCEMENTS_SUMMARY.md

---

## 8. Architecture Patterns

### Retry Pattern with Exponential Backoff

**Implementation:** `client.py:_execute_with_retry()`

```python
async def _execute_with_retry(self, operation_name: str, operation_func):
    """Execute with automatic retry and exponential backoff."""
    last_error = None

    for attempt in range(self.max_retries):
        try:
            return await operation_func()
        except Exception as e:
            last_error = e
            if attempt < self.max_retries - 1:
                delay = 2 ** attempt  # Exponential: 1s, 2s, 4s, 8s, 16s
                await asyncio.sleep(delay)

    raise MCPConnectionError(f"Failed after {self.max_retries} attempts") from last_error
```

**When to Use:**
- Network operations
- External API calls
- Any transient failures

### Bridge Pattern for LLM Abstraction

**Implementation:** `llm_bridge/base.py:LLMBridge`

```python
class LLMBridge(ABC):
    """Abstract base for LLM integrations."""

    @abstractmethod
    def format_tools(self, tools): ...

    @abstractmethod
    async def submit_query(self, query, tools): ...

    @abstractmethod
    def parse_tool_call(self, response): ...

    async def process_query(self, query):
        """Template method - same for all providers."""
        tools = await self.mcp_client.list_tools()
        formatted = self.format_tools(tools)
        response = await self.submit_query(query, formatted)
        tool_call = self.parse_tool_call(response)
        result = await self.mcp_client.invoke_tool(
            tool_call["name"],
            tool_call["parameters"]
        )
        return result
```

**Benefits:**
- Easy to add new providers
- Consistent interface
- Shared logic in base class

### Data Classes for Type Safety

**Implementation:** Throughout `client.py`

```python
@dataclass
class ToolDef:
    """Immutable tool definition."""
    name: str
    description: str
    parameters: List[ToolParameter]
    metadata: Optional[Dict[str, Any]] = None
    identifier: str = ""
```

**Benefits:**
- Type checking
- Automatic `__init__`, `__repr__`
- Immutability (if frozen=True)
- Clear structure

### Context Manager for Resource Cleanup

**Implementation:** Throughout async operations

```python
async with sse_client(self.endpoint) as (read, write):
    # Resources automatically cleaned up
    await write(request)
    response = await read()
```

**Always Use For:**
- Network connections
- File operations
- Database connections
- Any resources needing cleanup

---

## 9. Troubleshooting

### Common Issues and Solutions

#### Issue: Import Errors
```
ImportError: cannot import name 'MCPClient' from 'mcp_sse_client'
```

**Solution:**
```bash
# Reinstall in editable mode
pip install -e .

# Or check __init__.py exports
```

#### Issue: Async Event Loop Errors
```
RuntimeError: This event loop is already running
```

**Solution:**
```python
# In Streamlit or Jupyter
import asyncio
import nest_asyncio
nest_asyncio.apply()

# Or use asyncio.run() in scripts
asyncio.run(main())
```

#### Issue: Connection Timeouts
```
MCPTimeoutError: Operation timed out after 30.0 seconds
```

**Solution:**
```python
# Increase timeout
client = MCPClient("http://localhost:8000/sse", timeout=60.0)

# Or check server availability
if await client.check_connection():
    # Server is up
```

#### Issue: LLM API Errors
```
openai.error.AuthenticationError: Invalid API key
```

**Solution:**
```python
# Check environment variable
import os
api_key = os.environ.get("OPENAI_API_KEY")
if not api_key:
    raise ValueError("OPENAI_API_KEY not set")

bridge = OpenAIBridge(client, api_key=api_key)
```

#### Issue: Test Failures
```
TypeError: object AsyncMock can't be used in 'await' expression
```

**Solution:**
```python
# Ensure AsyncMock returns awaitable
mock_client = AsyncMock()
mock_client.list_tools.return_value = []  # Not awaitable - wrong!

# Correct:
mock_client = AsyncMock()
mock_client.list_tools = AsyncMock(return_value=[])  # Awaitable - correct!
```

---

## 10. AI Assistant Best Practices

### When Working on This Codebase

#### DO:
✅ **Read existing code patterns first** before implementing new features
✅ **Follow the established architecture** (Bridge pattern for LLMs, etc.)
✅ **Write tests** for all new functionality
✅ **Update documentation** when changing public APIs
✅ **Use type hints** on all functions and methods
✅ **Handle errors properly** with custom exceptions
✅ **Use async/await** for all I/O operations
✅ **Check for existing utilities** before creating new ones
✅ **Run tests and linting** before committing
✅ **Write clear commit messages** following conventional commits

#### DON'T:
❌ **Break existing APIs** without discussion
❌ **Use blocking I/O** (requests, time.sleep, etc.)
❌ **Catch generic Exception** without re-raising
❌ **Use print()** for logging in library code
❌ **Commit without running tests**
❌ **Skip documentation updates**
❌ **Add dependencies** without updating requirements.txt
❌ **Create large monolithic files** (keep modules focused)

### Code Review Checklist

Before committing, verify:

- [ ] All tests pass (`make test`)
- [ ] Code is formatted (`make format`)
- [ ] No linting errors (`make lint`)
- [ ] Type hints are present
- [ ] Docstrings are complete
- [ ] Error handling is appropriate
- [ ] No blocking I/O in async functions
- [ ] Documentation is updated
- [ ] No sensitive data (API keys, etc.) in code
- [ ] Commit message follows conventions

### Understanding This Codebase

**Start Here:**
1. Read `README.md` for overview
2. Read this `CLAUDE.md` for architecture
3. Look at `examples/usage_example.py` for basic usage
4. Look at `client.py` for core implementation
5. Look at `llm_bridge/base.py` for abstraction pattern
6. Look at one bridge implementation (e.g., `openai_bridge.py`)

**Mental Model:**
```
User Query
    ↓
LLM Bridge (OpenAI/Anthropic/Ollama)
    ↓
Format Converter (to_openai_format, etc.)
    ↓
LLM API (tool selection)
    ↓
MCPClient (tool invocation)
    ↓
MCP Server (via SSE)
    ↓
Tool Result
```

### Making Changes Safely

**For Small Changes:**
1. Create feature branch
2. Make change
3. Add test
4. Run tests locally
5. Commit and push

**For Large Changes:**
1. Create feature branch
2. Write design doc (in PR description)
3. Get feedback on approach
4. Implement incrementally
5. Add comprehensive tests
6. Update all affected documentation
7. Create PR with detailed description

### Working with Async Code

**Common Patterns:**

```python
# Running async function in sync context
import asyncio
result = asyncio.run(async_function())

# Multiple concurrent operations
results = await asyncio.gather(
    operation1(),
    operation2(),
    operation3()
)

# Timeout protection
async with asyncio.timeout(30.0):
    result = await long_operation()

# Retry with backoff
for attempt in range(max_retries):
    try:
        return await operation()
    except TransientError:
        await asyncio.sleep(2 ** attempt)
```

### Debugging Tips

**Enable Debug Logging:**
```python
import logging
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger("mcp_sse_client")
```

**Inspect SSE Stream:**
```python
# Add logging in client.py
logger.debug(f"SSE event: {event}")
```

**Test with Mock Server:**
```python
# Use httpx or aiohttp to create mock MCP server
# Or use pytest-httpserver for integration tests
```

---

## Quick Reference

### File Locations

| What | Where |
|------|-------|
| Main client | `mcp_sse_client/client.py` |
| LLM bridges | `mcp_sse_client/llm_bridge/` |
| Format converters | `mcp_sse_client/format_converters.py` |
| Tests | `tests/` |
| Examples | `mcp_sse_client/examples/` |
| Streamlit app | `mcp-streamlit-app/app.py` |
| Requirements | `requirements.txt` |
| Setup | `setup.py` |

### Key Commands

| Task | Command |
|------|---------|
| Install dev | `make dev` |
| Run tests | `make test` |
| Format code | `make format` |
| Lint code | `make lint` |
| Build package | `make build` |
| Clean artifacts | `make clean` |

### Import Paths

```python
# Core client
from mcp_sse_client import MCPClient, MCPConnectionError, MCPTimeoutError

# LLM bridges
from mcp_sse_client.llm_bridge import (
    OpenAIBridge,
    AnthropicBridge,
    OllamaBridge
)

# Data classes
from mcp_sse_client.client import ToolDef, ToolParameter, ToolInvocationResult

# Format converters
from mcp_sse_client.format_converters import to_openai_format, to_anthropic_format
```

---

## Additional Resources

- **Main Documentation:** [README.md](README.md)
- **Development Guide:** [DEVELOPMENT.md](DEVELOPMENT.md)
- **Project Status:** [UPDATES.md](UPDATES.md)
- **Enhancement History:** [ENHANCEMENTS_SUMMARY.md](ENHANCEMENTS_SUMMARY.md)
- **MCP Protocol:** https://github.com/modelcontextprotocol/
- **Python Async Guide:** https://docs.python.org/3/library/asyncio.html

---

**Document Maintained By:** Development Team + AI Assistants
**Last Updated:** 2025-11-17
**Next Review:** When architecture changes significantly
