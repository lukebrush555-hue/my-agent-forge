# Getting Started with Agent Forge

Agent Forge is a template for creating AI-powered agent applications using Anthropic's Claude API. This guide will help you start a new repository and get your custom agent up and running.

## Quick Start

### 1. Clone or Fork This Repository

**Option A: Fork on GitHub**
```bash
# Fork this repository on GitHub, then clone your fork
git clone https://github.com/YOUR-USERNAME/your-agent-name.git
cd your-agent-name
```

**Option B: Use as Template**
```bash
# Create a new repository from this template
# On GitHub: Click "Use this template" button
# Or clone and remove git history:
git clone https://github.com/original-repo/agent-forge.git my-new-agent
cd my-new-agent
rm -rf .git
git init
git add .
git commit -m "Initial commit from Agent Forge template"
```

### 2. Install Dependencies

```bash
cd agent-forge-clone
npm install
```

This will install the Anthropic SDK and any other required dependencies.

### 3. Set Up Your Anthropic API Key

Create a `.env` file in the `agent-forge-clone` directory:

```bash
echo "ANTHROPIC_API_KEY=your-api-key-here" > .env
```

Get your API key from: https://console.anthropic.com/

### 4. Customize Your Agent

Edit the following files to customize your agent:

**agent-forge-clone/api/process.js** - Define your agent's behavior:
```javascript
const SECRET_PROMPT = `You are an expert [YOUR DOMAIN] assistant...
1. [Your instruction 1]
2. [Your instruction 2]
...
User's query: `;
```

**agent-forge-clone/index.html** - Update the UI:
- Line 306: Change the agent title (e.g., "Historical Research Agent")
- Line 279: Update the system prompt description
- Line 317: Change the input placeholder text

### 5. Connect to Anthropic API

Replace the mock response in `api/process.js` with actual API calls:

```javascript
const Anthropic = require('@anthropic-ai/sdk');

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

module.exports = async function handler(req, res) {
  // ... existing CORS and validation code ...

  try {
    const { userQuery } = req.body;
    const fullPrompt = SECRET_PROMPT + userQuery;

    const message = await anthropic.messages.create({
      model: "claude-sonnet-4-5-20250929",
      max_tokens: 1024,
      messages: [
        { role: "user", content: fullPrompt }
      ],
    });

    return res.status(200).json({
      success: true,
      response: message.content[0].text
    });
  } catch (error) {
    console.error('Error:', error);
    return res.status(500).json({
      success: false,
      error: 'Failed to process request'
    });
  }
}
```

### 6. Test Locally

Install Vercel CLI for local development:

```bash
npm install -g vercel
cd agent-forge-clone
vercel dev
```

Open http://localhost:3000 in your browser and test your agent.

### 7. Deploy to Vercel

```bash
vercel deploy
```

Follow the prompts to deploy your agent to production.

## Project Structure

```
agent-forge-clone/
├── index.html       # Frontend UI
├── api/
│   └── process.js   # Backend API handler (Vercel serverless function)
├── package.json     # Dependencies
├── vercel.json      # Deployment configuration
└── .env            # Environment variables (create this)
```

## Customization Options

### Change the Agent's Purpose

The current template is configured as a "Historical Research Agent". You can create any type of agent by:

1. Updating the `SECRET_PROMPT` in `api/process.js`
2. Changing the UI text in `index.html`
3. Modifying the styling/colors to match your brand

### Add File Upload Support

The UI has placeholders for file uploads (Uploaded Files, Websites). To enable:

1. Add file input elements in `index.html`
2. Handle file parsing in `api/process.js`
3. Include file content in the prompt sent to Claude

### Add Multiple Output Formats

The UI shows "Text Summary" and "Mind Map" options. To implement:

1. Add output format selection logic in the frontend
2. Process responses differently based on format in the backend
3. Render formatted output in the response area

## Environment Variables

Create `.env` file with:

```
ANTHROPIC_API_KEY=your_api_key_here
```

For production (Vercel):
1. Go to your Vercel project settings
2. Navigate to "Environment Variables"
3. Add `ANTHROPIC_API_KEY` with your key

## Common Issues

**API calls not working locally?**
- Ensure `.env` file exists with valid API key
- Check that you're running `vercel dev` (not a simple file server)

**Deployment fails?**
- Verify `vercel.json` configuration
- Check that all dependencies are in `package.json`
- Ensure environment variables are set in Vercel dashboard

**CORS errors?**
- CORS headers are already configured in `api/process.js`
- Ensure you're making requests to the correct endpoint (`/api/process`)

## Next Steps

1. Customize your agent's personality and expertise
2. Add authentication if needed
3. Implement usage tracking and rate limiting
4. Add conversation history/memory
5. Create additional agent types for different use cases

## Resources

- [Anthropic API Documentation](https://docs.anthropic.com/)
- [Vercel Documentation](https://vercel.com/docs)
- [Claude Prompt Engineering](https://docs.anthropic.com/claude/docs/prompt-engineering)

## Support

For issues or questions:
- Check the Anthropic documentation
- Review Vercel deployment logs
- Ensure your API key is valid and has credits

Happy building!
