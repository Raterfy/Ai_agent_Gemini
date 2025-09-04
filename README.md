# Ai_agent_Gemini

This project is an agentic Python application powered by Google Gemini, designed to interact with code and files using natural language prompts. It can:

- List files and directories
- Read file contents
- Execute Python files with optional arguments
- Write or overwrite files
- Run and fix code (like a calculator app)

## Features
- Conversational agent loop: The AI can plan, call tools, and iterate based on results.
- Secure: Sensitive data (API keys) are kept in `.env` and ignored by git.
- Extensible: Easily add new tools/functions for the agent to use.

## Usage
1. Clone the repo:
   ```sh
   git clone https://github.com/Raterfy/Ai_agent_Gemini.git
   cd Ai_agent_Gemini
   ```
2. Create a `.env` file and add your Gemini API key (you can generate a free key in Google AI Studio at https://aistudio.google.com/):
   ```
   GEMINI_API_KEY=your_api_key_here
   ```
3. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```

## Example Usage

Run the agent with a prompt:
```sh
uv run main.py "fix the bug: 3 + 7 * 2 shouldn't be 20" --verbose
```

You can also ask questions about the calculator:
```sh
uv run main.py "how does the calculator render results to the console?"
```

## Models
- This project uses the free model `gemini-2.0-flash-001` from Google Gemini.

## Calculator App
- The agent can inspect, run, and fix the calculator app in the `calculator` directory.
- Example prompt: `how does the calculator render results to the console?`

## Security
- `.env` is in `.gitignore` so your API key is never pushed.

## License
MIT
