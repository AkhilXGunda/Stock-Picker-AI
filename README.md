# Stock Picker AI

An intelligent multi-agent system powered by [CrewAI](https://crewai.com) that automatically identifies trending companies, conducts comprehensive financial research, and provides investment recommendations with real-time notifications.

## 🚀 Features

- **Automated Company Discovery**: Finds trending companies in specified sectors using real-time news analysis
- **Comprehensive Research**: Conducts detailed financial analysis including market position, competitive landscape, and future outlook
- **Intelligent Stock Selection**: AI-powered decision making to pick the best investment opportunity
- **Real-time Notifications**: Push notifications for investment decisions via Pushover integration
- **Memory System**: Advanced memory capabilities including long-term, short-term, and entity memory for learning and context retention
- **Structured Output**: Generates structured JSON reports and markdown decisions for easy consumption

## 🏗️ Architecture

The system uses a hierarchical crew of specialized AI agents:

- **Trending Company Finder**: Identifies companies making headlines in specified sectors
- **Financial Researcher**: Conducts deep-dive analysis on trending companies
- **Stock Picker**: Synthesizes research to make final investment recommendations
- **Manager**: Orchestrates the workflow and delegates tasks efficiently

## 📋 Prerequisites

- Python >=3.10 <3.13
- [UV](https://docs.astral.sh/uv/) package manager
- OpenAI API key
- Pushover credentials (optional, for notifications)

## 🛠️ Installation

1. **Install UV** (if not already installed):
```bash
pip install uv
```

2. **Clone and navigate to the project**:
```bash
git clone <repository-url>
cd stock_picker
```

3. **Install dependencies**:
```bash
crewai install
```

4. **Set up environment variables**:
Create a `.env` file in the project root:
```bash
OPENAI_API_KEY=your_openai_api_key_here
PUSHOVER_USER=your_pushover_user_key  # Optional
PUSHOVER_TOKEN=your_pushover_token    # Optional
```

## 🚀 Usage

### Basic Usage

Run the stock picker with default settings (Technology sector):

```bash
crewai run
```

### Custom Configuration

The system is highly configurable through YAML files:

- **`src/stock_picker/config/agents.yaml`**: Define agent roles, goals, and backstories
- **`src/stock_picker/config/tasks.yaml`**: Configure task descriptions and workflows
- **`src/stock_picker/crew.py`**: Customize crew behavior and memory settings
- **`src/stock_picker/main.py`**: Modify input parameters and sector focus

### Example: Custom Sector Analysis

To analyze a different sector, modify the inputs in `main.py`:

```python
inputs = {
    'sector': 'Healthcare',  # Change sector here
    "current_date": str(datetime.now())
}
```

## 📊 Output

The system generates several output files in the `output/` directory:

- **`trending_companies.json`**: List of discovered trending companies with tickers and reasons
- **`research_report.json`**: Comprehensive financial analysis of each company
- **`decision.md`**: Final investment recommendation with detailed rationale
- **`report.md`**: Overall analysis report

## 🧠 Memory System

The project includes advanced memory capabilities:

- **Long-term Memory**: Persistent storage across sessions using SQLite
- **Short-term Memory**: Context-aware memory using RAG (Retrieval-Augmented Generation)
- **Entity Memory**: Tracks key information about companies and entities

## 🔧 Customization

### Adding New Tools

Create custom tools in `src/stock_picker/tools/` and integrate them with agents:

```python
@agent
def your_agent(self) -> Agent:
    return Agent(
        config=self.agents_config['your_agent'],
        tools=[YourCustomTool()]
    )
```

### Modifying Workflow

Adjust the task flow in `config/tasks.yaml` to add new analysis steps or change the research process.

## 📁 Project Structure

```
stock_picker/
├── src/stock_picker/
│   ├── config/
│   │   ├── agents.yaml      # Agent configurations
│   │   └── tasks.yaml       # Task definitions
│   ├── tools/
│   │   └── push_tool.py     # Push notification tool
│   ├── crew.py              # Main crew definition
│   └── main.py              # Entry point
├── output/                  # Generated reports and data
├── memory/                  # Memory storage files
└── pyproject.toml          # Project dependencies
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support, questions, or feedback:

- 📚 [CrewAI Documentation](https://docs.crewai.com)
- 🐛 [GitHub Issues](https://github.com/joaomdmoura/crewai/issues)
- 💬 [Discord Community](https://discord.com/invite/X4JWnZnxPb)
- 🤖 [Chat with Docs](https://chatg.pt/DWjSBZn)

## ⚠️ Disclaimer

This tool is for educational and research purposes only. It should not be considered as financial advice. Always conduct your own research and consult with financial professionals before making investment decisions.

---
