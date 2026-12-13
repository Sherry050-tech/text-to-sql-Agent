# Text-to-SQL Agent

An LLM-powered Text-to-SQL application that allows users to query a relational database using natural language. Built with Google's Gemini API, the Model Context Protocol (MCP), SQLite, and Streamlit.

The agent dynamically discovers database tables and schemas, generates SQL queries, executes read-only queries through MCP tools, and returns natural-language answers. It can also generate interactive data visualizations when a question benefits from a chart.

## Overview

Writing SQL queries manually can be challenging for users who aren't familiar with database structures or SQL syntax.

This project explores how an AI agent can bridge that gap by translating natural-language questions into SQL, interacting with a database through structured MCP tools, and presenting the results in an accessible format.

The application currently uses the **Chinook sample database (SQLite)** as its data source.

## Features

- **Natural Language Querying:** Ask questions about database records using everyday language.
- **LLM-Powered SQL Generation:** Uses Google's Gemini API to interpret questions and generate SQL queries.
- **MCP Integration:** Uses the Model Context Protocol to expose database operations as tools that the AI agent can discover and invoke.
- **Dynamic Schema Discovery:** Retrieves available database tables and their schemas before constructing queries.
- **Read-Only SQL Execution:** Executes read queries against SQLite using a read-only database connection.
- **Interactive Visualizations:** Generates bar, line, pie, and scatter charts using Plotly.
- **Streamlit Chat Interface:** Provides a conversational interface for interacting with the agent.
- **User Authentication:** Supports user registration and login with bcrypt password hashing.
- **Prompt and Tool Logging:** Records prompts, tool calls, SQL queries, and execution results for inspection.

## Architecture

The application uses a tool-calling architecture in which Gemini interacts with database functionality through an MCP server.

```mermaid
flowchart TD
    A[User Natural Language Query] --> B[Streamlit Interface]
    B --> C[Gemini LLM]
    C --> D[MCP Client]
    D --> E[FastMCP Server]
    E --> F[Database Tools]
    F --> G[(Chinook SQLite Database)]
    G --> F
    F --> E
    E --> D
    D --> C
    C --> H[Natural Language Response]
    C --> I[Chart Generation Tool]
    I --> J[Plotly Visualization]
    H --> B
    J --> B
```

### How It Works

1. The user submits a natural-language question through the Streamlit interface.
2. The application initializes a Gemini client and connects to the MCP server.
3. The MCP client discovers the available database tools.
4. Gemini interprets the question and requests the relevant tools.
5. The agent retrieves database tables and schemas when needed.
6. Gemini generates an appropriate SQLite query and invokes the query execution tool.
7. The MCP server executes the query and returns the results.
8. Gemini processes the results and generates a natural-language response.
9. When a visualization is appropriate, the agent requests a chart specification, which Streamlit renders using Plotly.

## MCP Tools

The project implements four tools using **FastMCP**.

| Tool | Description |
|---|---|
| `list_database_tables` | Retrieves the available database tables. |
| `get_table_schema` | Retrieves the SQL schema for specified tables. |
| `execute_read_query` | Executes read-only SQL queries and returns up to 100 rows. |
| `generate_chart` | Creates chart specifications from query results. |

These tools allow the LLM to interact with the database through structured operations rather than relying on direct database access from the model.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Google Gemini API | LLM and function/tool calling |
| Model Context Protocol (MCP) | AI-to-database tool communication |
| FastMCP | MCP server implementation |
| SQLite | Relational database |
| Streamlit | Interactive chat interface |
| Plotly | Interactive data visualization |
| Pandas | Tabular data processing |
| bcrypt | Password hashing |

## Project Structure

```text
text-to-sql-Agent/
│
├── agent.py           # Gemini agent and MCP client integration
├── app.py             # Streamlit application and chat interface
├── auth.py            # User registration and authentication
├── chinook_mcp.py     # FastMCP server and database tools
│
├── chinook.db         # Chinook sample SQLite database
├── users.db           # Local user database (created automatically)
│
├── requirements.txt   # Python dependencies
├── .gitignore
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/text-to-sql-Agent.git

cd text-to-sql-Agent
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```bash
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Gemini API Key

Obtain a Gemini API key from [Google AI Studio](https://aistudio.google.com/).

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Alternatively, set `GEMINI_API_KEY` or `GOOGLE_API_KEY` as an environment variable.

The application loads the API key from the environment or the local `.env` file.

**Important:** Never commit your API key or `.env` file to GitHub.

### 5. Run the Application

Start the Streamlit interface:

```bash
streamlit run app.py
```

Open the local URL provided by Streamlit in your browser.

Register an account or log in to start querying the Chinook database.

### 6. Run the Terminal Agent (Optional)

The project also includes a command-line interface:

```bash
python agent.py
```

This starts the Gemini-powered terminal agent, which communicates with the MCP server and allows database questions directly through the terminal.

## Example Queries

Once the application is running, try asking:

**Database Exploration**
- What tables are available in the database?
- Show me the structure of the Artist table.
- What information is stored in the Invoice table?

**Data Analysis**
- Which artists have the most albums?
- What are the top 10 most expensive tracks?
- Which customers have spent the most money?
- What is the total revenue generated by each country?

**Data Visualization**
- Create a bar chart showing the top 10 artists by number of albums.
- Plot monthly invoice totals.
- Show a pie chart of revenue by country.

The agent can inspect the database schema, execute the required SQL queries, and formulate answers from the returned results.

## Database

This project currently uses the **Chinook sample database**, a relational database representing a digital music store.

It includes entities such as:

- Artists
- Albums
- Tracks
- Genres
- Customers
- Employees
- Invoices
- Invoice Items
- Playlists

The database provides a useful environment for experimenting with relational queries, joins, aggregations, and analytical questions.

## Current Limitations

This repository represents a working prototype and experimentation with LLM-powered database interaction.

Current limitations include:

- SQLite and the bundled Chinook database are the configured data source.
- The application is not yet designed for arbitrary external database connections.
- SQL validation uses a basic forbidden-keyword check alongside SQLite read-only connection mode; it is not a complete SQL security solution.
- Query results are limited to 100 rows.
- Conversation history is maintained in Streamlit session state rather than persistent conversation storage.
- Automated SQL accuracy benchmarks and a comprehensive test suite are not currently included.
- The application requires a configured Gemini API key and internet connectivity for model access.

This project is not intended to be deployed as a production database-access service in its current form.

## Future Improvements

Potential directions for further development:

- Support for additional relational databases such as PostgreSQL and MySQL.
- Configurable database connections.
- Stronger SQL validation and execution safeguards.
- SQL accuracy evaluation and automated testing.
- Persistent conversation history.
- Improved query optimization and error handling.
- Packaging the MCP functionality for integration with external AI coding agents and agent skill ecosystems.


*Built as an exploration of natural-language database interaction, LLM tool calling, and the Model Context Protocol.*
