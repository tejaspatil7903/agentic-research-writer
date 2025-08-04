# 🧠 Autonomous Research & Writing Agent

A multi-agent system built using **LangGraph**, **Groq LLaMA3**, and tool integrations for performing autonomous research and generating professional summaries. This project demonstrates the power of agentic workflows using **LangChain**, **LangGraph**, and **LLMs**.

---

## 🚀 Features

* 🔍 **Research Agent**: Uses Tavily Web Search to gather relevant web data.
* ✍️ **Writer Agent**: Generates clear, structured summaries of the research.
* 🛠️ **Tools Integrated**:

  * `web_search_tool`: Uses Tavily for real-time web results.
  * `writer_summary`: Summarizes large content chunks into brief reports.
* 🧠 Built on **LangGraph** and **LangChain's Runnable Agents architecture**.

---

## 📂 Project Structure

```bash
.
├── agent.ipynb           # Main Jupyter Notebook containing the LangGraph agent logic
├── README.md             # Project documentation (you're reading it!)
```

---

## 🛠️ Tech Stack

* **LangChain**
* **LangGraph**
* **Groq LLaMA3-8B-8192**
* **Tavily Search API**
* **Python 3.10+**

---

## 🧪 How It Works

1. **User Prompt**: The user inputs a research query.
2. **Research Agent**: Uses a tool (Tavily API) to gather relevant web data.
3. **Tool Executor**: Executes tools if any were triggered by the model.
4. **Writer Agent**: Takes the raw results and writes a professional research summary.

The agent state flows through nodes like this:

```mermaid
graph TD
    A[User Prompt] --> B[Research Agent]
    B --> C[Tool Executor]
    C --> D[Writer Agent]
    D --> E[End]
```

---

## 📦 Setup Instructions

1. **Clone the repository**:

```bash
git clone https://github.com/tejaspatil7903/agentic-research-writer.git
cd agentic-research-writer
```

2. **Install dependencies** using [uv](https://github.com/astral-sh/uv) or pip:

```bash
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

> Alternatively:

```bash
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
```

3. **Add your API keys** in a `.env` file:

```env
GROQ_API_KEY=your_groq_key
TAVILY_API_KEY=your_tavily_key
```

---

## 🔗 Usage

You can run the Jupyter notebook to test the full pipeline end-to-end:

```bash
jupyter notebook agent.ipynb
```

1. Enter a prompt like:

   > "Research and summarize the impact of Generative AI on e-commerce in 2025."

2. The agent will:

   * Use Tavily to search the web
   * Summarize findings
   * Output a well-structured report

---

## 🔧 Future Improvements

* Integrate memory for context-aware conversations
* Add PDF & YouTube tools
* Add Streamlit UI (WIP)
* Add vectorstore to cache previous knowledge

---

## 🙌 Acknowledgements

* [LangChain](https://www.langchain.com/)
* [LangGraph](https://docs.langgraph.dev/)
* [Tavily API](https://app.tavily.com/)
* [Groq](https://console.groq.com/)

---

## 📈 Example Output

> "The rapid adoption of Generative AI in e-commerce is transforming customer experiences through personalization, automated content generation, and intelligent chatbots..."

---

## 📊 License

This project is licensed under the MIT License.

---

## 👥 Author

**Tejas Vinod Patil**
[LinkedIn](https://www.linkedin.com/in/tejasvpatil7903/)
[GitHub](https://github.com/tejaspatil7903)
