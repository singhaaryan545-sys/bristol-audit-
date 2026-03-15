# bristol-audit-

Official Audit Dashboard.

## AI Assistant

This project includes a lightweight AI assistant endpoint (`/api/ai`) that can answer basic questions about the dashboard.

### Setup

1. Create an OpenAI API key: https://platform.openai.com/
2. Set the environment variable:

```bash
export OPENAI_API_KEY="sk-..."
```

3. Install dependencies:

```bash
npm install
```

4. Run the server:

```bash
npm start
```

5. Open `http://localhost:3000` and ask the AI using the chat box at the bottom of the dashboard.

