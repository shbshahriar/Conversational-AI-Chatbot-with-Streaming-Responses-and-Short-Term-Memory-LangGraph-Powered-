# Streamlit Chatbot with LangGraph Backend

This project is a chatbot web application built with Streamlit for the frontend and a LangGraph-based backend. It supports both standard and streaming chat interfaces, and features short-term memory for conversation context.

## Features
- **Interactive chat UI** using Streamlit
- **Streaming responses**: See AI replies as they are generated (in `streamlit_frontend_streaming.py`)
- **Short-term memory**: Maintains conversation history during your session
- **Configurable session/thread management**

## Project Structure

```
chatbot-in-langgraph-main/
├── langgraph_backend.py
├── streamlit_frontend.py
├── streamlit_frontend_streaming.py
├── requirements.txt
├── README.md
├── myvenv/           # Python virtual environment (recommended)
├── env/              # (Optional) Alternative virtual environment
├── __pycache__/      # Python cache files
```
## Requirements
- Python 3.8+
- All dependencies listed in `requirements.txt`
- (Recommended) Use the provided `myvenv` virtual environment

## Installation
1. **Clone the repository** (if not already):
   ```powershell
   git clone https://github.com/shbshahriar/Conversational-AI-Chatbot-with-Streaming-Responses-and-Short-Term-Memory-LangGraph-Powered-
   cd Conversational-AI-Chatbot-with-Streaming-Responses-and-Short-Term-Memory-LangGraph-Powered-
   ```
2. **Activate the virtual environment** (Windows):
   ```powershell
   .\myvenv\Scripts\activate
   ```
   Or create a new one:
   ```powershell
   python -m venv myvenv
   .\myvenv\Scripts\activate
   ```
3. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

## Running the App
1. Make sure your virtual environment is activated.
2. To run the standard chat interface:
   ```powershell
   streamlit run streamlit_frontend.py
   ```
3. To run the streaming chat interface:
   ```powershell
   streamlit run streamlit_frontend_streaming.py
   ```
4. The app will open in your default web browser. If not, visit the URL shown in the terminal (usually http://localhost:8501).

## File Overview
- `streamlit_frontend.py`: Main Streamlit app for the chatbot UI (standard, non-streaming).
- `streamlit_frontend_streaming.py`: Streamlit app with streaming AI responses.
- `langgraph_backend.py`: Backend logic for handling chatbot responses and memory.
- `requirements.txt`: Python dependencies.

## Notes
- Ensure `langgraph_backend.py` and all required backend dependencies are present.
- If you encounter missing package errors, install them using pip inside your virtual environment.

## License
MIT License 
