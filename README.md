# LangGraph Chatbot with Web Search

A conversational AI chatbot built with LangGraph that can search the web for current information using DuckDuckGo.

## Features

- 💬 Conversational AI with memory and thread management
- 🔍 Web search capability using DuckDuckGo
- 🧮 Calculator tool for basic arithmetic
- 📈 Stock price lookup tool
- 💾 Persistent conversation history using SQLite

## Setup

### 1. Install Dependencies

Run the installation script to install all required packages:

```bash
python install_dependencies.py
```

Or install manually:

```bash
pip install -r requirements.txt
```

### 2. Environment Setup

Create a `.env` file in the project root with your Google API key:

```
GOOGLE_API_KEY=your_google_api_key_here
```

### 3. Run the Application

Start the backend server:
```bash
python api_server.py
```

In a separate terminal, start the frontend:
```bash
streamlit run frontend.py
```

## Troubleshooting

### DuckDuckGo Search Not Working

If the web search functionality is not working, try these steps:

1. **Check Dependencies**: Ensure `duckduckgo-search` is installed:
   ```bash
   pip install duckduckgo-search
   ```

2. **Test Search Functionality**: Run the test script:
   ```bash
   python test_search.py
   ```

3. **Check Network Connection**: DuckDuckGo search requires internet connectivity.

4. **View Logs**: Check the console output for error messages when using the search tool.

5. **Alternative Search**: If DuckDuckGo is blocked in your region, the tool will provide a fallback message.

### Common Issues

- **Import Errors**: Make sure all dependencies are installed correctly
- **API Key Issues**: Verify your Google API key is valid and has the necessary permissions
- **Network Issues**: Check your internet connection for web search functionality

## Usage

1. Open the Streamlit interface in your browser
2. Type your question or request
3. The chatbot will automatically use the appropriate tools:
   - Web search for current events and news
   - Calculator for mathematical operations
   - Stock price lookup for financial data

## Example Queries

- "What are the current news headlines in India today?"
- "Calculate 15 * 23"
- "What's the current stock price of AAPL?"
- "Tell me about the latest technology trends"

## Project Structure

```
langraph_chatbot/
├── backend.py              # Main backend logic with tools
├── frontend.py             # Streamlit frontend interface
├── api_server.py           # API server (if needed)
├── requirements.txt        # Python dependencies
├── install_dependencies.py # Installation script
├── test_search.py          # Search functionality test
├── README.md              # This file
└── .env                   # Environment variables (create this)
```

## Tools Available

1. **Web Search**: Searches the web for current information using DuckDuckGo
2. **Calculator**: Performs basic arithmetic operations
3. **Stock Price**: Fetches real-time stock prices using Alpha Vantage API

## Contributing

Feel free to submit issues and enhancement requests!
