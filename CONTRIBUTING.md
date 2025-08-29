# 🤝 Contributing to Sales-Super-Agent-AI

Thank you for your interest in contributing to Sales-Super-Agent-AI! This guide will help you get started with contributing to our AI-powered sales automation platform.

## 📋 Table of Contents

- [🚀 Quick Start](#-quick-start)
- [🎯 Ways to Contribute](#-ways-to-contribute)
- [🛠️ Development Setup](#️-development-setup)
- [📝 Code Style Guidelines](#-code-style-guidelines)
- [🧪 Testing Requirements](#-testing-requirements)
- [📤 Submitting Changes](#-submitting-changes)
- [🐛 Bug Reports](#-bug-reports)
- [💡 Feature Requests](#-feature-requests)
- [📞 Getting Help](#-getting-help)

---

## 🚀 Quick Start

1. **Fork the repository** on GitHub
2. **Clone your fork** locally
3. **Create a feature branch** from `main`
4. **Make your changes** following our guidelines
5. **Test thoroughly** with our test suite
6. **Submit a pull request** with clear description

```bash
# Quick setup commands
git clone https://github.com/YOUR_USERNAME/Sales-Super-Agent-AI.git
cd Sales-Super-Agent-AI
git checkout -b feature/your-amazing-feature
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

---

## 🎯 Ways to Contribute

### 🤖 Agent Development
- **New Agents**: Social media sentiment, competitive intelligence, lead scoring
- **Agent Enhancements**: Improved algorithms, better personalization
- **Performance Optimization**: Speed improvements, memory efficiency

### 📊 Data & Analytics
- **Sample Datasets**: Anonymized, realistic sales data
- **Analytics Features**: Advanced metrics, visualization tools
- **Performance Benchmarks**: Speed and accuracy measurements

### 🔧 Infrastructure
- **DevOps**: Docker containers, CI/CD improvements
- **Cloud Deployment**: AWS, GCP, Azure guides
- **Monitoring**: Logging, alerting, health checks

### 📚 Documentation
- **Tutorials**: Step-by-step guides for specific use cases
- **API Documentation**: Method descriptions and examples
- **Best Practices**: Implementation patterns and recommendations

---

## 🛠️ Development Setup

### Prerequisites
- Python 3.8+
- Git
- Google Gemini API key

### Environment Setup
```bash
# 1. Clone and navigate
git clone https://github.com/Shivam-2WaysTech/Sales-Super-Agent-AI.git
cd Sales-Super-Agent-AI

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/macOS
# or
.\venv\Scripts\activate   # Windows

# 3. Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt  # Development dependencies

# 4. Setup environment
cp .env.example .env
# Edit .env with your API keys

# 5. Verify setup
python -c "import langgraph; print('✅ Setup successful!')"
pytest tests/ -v
```

### Development Dependencies
```bash
# Install additional development tools
pip install black flake8 mypy pytest-cov pre-commit

# Setup pre-commit hooks
pre-commit install
```

---

## 📝 Code Style Guidelines

### Python Code Standards

```python
# ✅ Good: Clear, documented, type-hinted
from typing import Dict, List, Any
import pandas as pd

class ExampleAgent:
    """
    Brief description of the agent's purpose.
    
    This agent specializes in [specific capability] by analyzing
    [input data types] and generating [output types].
    
    Attributes:
        llm: The language model instance
        data: Loaded dataset for processing
    """
    
    def __init__(self, llm) -> None:
        """Initialize agent with required dependencies."""
        self.llm = llm
        self.data: pd.DataFrame = None
    
    def process_task(self, task: Dict[str, Any]) -> Dict[str, Any]:
        """
        Process a task using the standard 3-phase pattern.
        
        Args:
            task: Task configuration and parameters
            
        Returns:
            Dict containing results, insights, and metadata
            
        Raises:
            ValueError: If task parameters are invalid
        """
        try:
            # Implementation follows prepare → analyze → generate pattern
            return self._execute_workflow(task)
        except Exception as e:
            logger.error(f"Task processing failed: {str(e)}")
            raise
```

### Code Formatting
- **Black**: Automatic code formatting
- **Line Length**: 88 characters maximum
- **Imports**: Organized with isort
- **Type Hints**: Required for all public methods

```bash
# Format code before committing
black .
isort .
flake8 .
mypy agents/
```

### Documentation Standards
- **Docstrings**: Google style for all classes and methods
- **Comments**: Explain complex logic, not obvious code
- **README Updates**: Include new features and changes

---

## 🧪 Testing Requirements

### Test Coverage Standards
- **Minimum Coverage**: 85% for new code
- **Critical Paths**: 95% coverage required
- **Integration Tests**: Required for agent interactions

### Running Tests
```bash
# Run all tests
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=agents --cov-report=html

# Run specific test categories
pytest tests/ -k "unit" -v
pytest tests/ -k "integration" -v
pytest tests/ -k "performance" -v
```

### Writing Tests
```python
# Example test structure
import pytest
from agents.example_agent import ExampleAgent

class TestExampleAgent:
    """Test suite for ExampleAgent functionality."""
    
    @pytest.fixture
    def agent(self, mock_llm):
        """Create agent instance for testing."""
        return ExampleAgent(mock_llm)
    
    def test_process_task_success(self, agent):
        """Test successful task processing."""
        task = {"type": "example", "data": "test_data"}
        result = agent.process_task(task)
        
        assert result["status"] == "completed"
        assert "insights" in result
        assert len(result["insights"]) > 0
    
    def test_process_task_invalid_input(self, agent):
        """Test error handling for invalid input."""
        with pytest.raises(ValueError):
            agent.process_task({})
```

---

## 📤 Submitting Changes

### Pull Request Process

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/descriptive-name
   ```

2. **Make Changes**
   - Follow code style guidelines
   - Add comprehensive tests
   - Update documentation

3. **Test Thoroughly**
   ```bash
   pytest tests/ -v
   black . && isort . && flake8 .
   ```

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: add new agent for social media analysis"
   ```

5. **Push and Create PR**
   ```bash
   git push origin feature/descriptive-name
   ```

### Commit Message Format
```
type(scope): brief description

Detailed explanation of changes made.

- List specific changes
- Include breaking changes
- Reference issues: Fixes #123
```

**Types**: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `chore`

### PR Requirements
- [ ] Clear description of changes
- [ ] Tests pass locally
- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] No breaking changes (or clearly marked)
- [ ] Linked to relevant issues

---

## 🐛 Bug Reports

### Before Reporting
1. **Search existing issues** to avoid duplicates
2. **Test with latest version** to ensure bug still exists
3. **Gather detailed information** about the environment

### Bug Report Template
```markdown
## 🐛 Bug Description
Brief, clear description of the issue

## 🔄 Steps to Reproduce
1. Step one
2. Step two
3. Step three

## 💻 Environment
- Python version: 3.x.x
- OS: Windows/macOS/Linux
- Sales-Super-Agent-AI version: x.x.x
- Dependencies: (if relevant)

## 📋 Expected Behavior
What should happen

## 📋 Actual Behavior
What actually happens

## 📊 Additional Context
- Error messages
- Log files
- Screenshots
- Related issues
```

---

## 💡 Feature Requests

### Feature Request Template
```markdown
## 💡 Feature Description
Clear, concise description of the proposed feature

## 🎯 Problem Statement
What problem does this solve?

## 🛠️ Proposed Solution
How should this feature work?

## 📈 Use Cases
- Use case 1: Description
- Use case 2: Description
- Use case 3: Description

## 🔄 Alternatives Considered
Other approaches you've thought about

## 📊 Additional Context
Mockups, examples, or related features
```

---

## 📞 Getting Help

### Communication Channels
- **💬 GitHub Discussions**: General questions and ideas
- **🐛 GitHub Issues**: Bug reports and feature requests
- **📧 Email**: [shivam@2ways.tech](mailto:shivam@2ways.tech) for private inquiries

### Response Times
- **🚨 Critical bugs**: Within 24 hours
- **🐛 Regular bugs**: Within 3-5 days
- **💡 Feature requests**: Within 1 week
- **❓ Questions**: Within 2-3 days

---

## 🏆 Recognition

Contributors are recognized through:
- **📜 Contributors List**: Added to README.md
- **🎉 Release Notes**: Mentioned in changelog
- **🌟 Special Thanks**: Featured in project updates
- **🏅 Contributor Badges**: GitHub profile recognition

---

## 📜 Code of Conduct

We are committed to providing a welcoming and inclusive environment. Please:

- **Be respectful** in all interactions
- **Be constructive** in feedback and criticism
- **Be collaborative** and help others learn
- **Be patient** with newcomers and questions

---

*Thank you for contributing to Sales-Super-Agent-AI! Together, we're building the future of AI-powered sales automation.* 🚀

**Maintained by**: [Shivam Chopra](https://github.com/superman-miles)  
**Project**: [Sales-Super-Agent-AI](https://github.com/Shivam-2WaysTech/Sales-Super-Agent-AI)
