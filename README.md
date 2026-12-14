# Coding Agent

An experimental command-line coding assistant built on the OpenAI Assistants API. You describe a task in natural language, and the agent reads files, writes files and runs shell commands inside a project directory you choose.

**Built:** January 2025 · **Role:** sole developer

## How it works

- **Tool calling:** the assistant (`gpt-4o-mini`) has three function tools: `read_file`, `write_file` and `execute_command`. All file paths are resolved relative to the chosen root directory.
- **Agent loop:** each request runs on an Assistants API thread. When the model asks for a tool, the script executes it locally and returns the output, until the run completes.
- **Retries:** if a run fails, is cancelled or expires, the request is retried, and the previous error is passed back to the model so it can try a different approach.
- **Conversation memory:** a single thread is kept for the session, so follow-up requests keep earlier context.

## Usage

```bash
git clone https://github.com/yousaf-360/coding-agent.git
cd coding-agent
pip install -r requirements.txt
# add OPENAI_API_KEY to a .env file
python main.py
```

Enter a root directory when prompted (or press Enter to use the current one), then type requests in natural language. Type `exit` to quit.

## ⚠️ Safety note

This is a learning project, not a production tool. The agent runs shell commands without a sandbox or a confirmation step, so only use it in a disposable directory.

