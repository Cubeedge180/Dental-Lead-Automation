# Clinics Lead Automation

Automation toolkit for clinic lead workflows with n8n integrations, MCP tooling, and a lightweight Express bridge service.

## Repository Layout
- `server.js`: Express service that receives workflow failure callbacks and triggers automated fixes.
- `n8n-mcp/`: MCP server for n8n tooling and template/workflow utilities.
- `n8n-skills/`: Skill definitions and guidance for workflow automation.
- `workflows/`: Workflow assets and configuration.

## Setup
1. Copy `.env.example` to `.env` and fill in required values.
2. Install root dependencies:
   - `npm install`
3. Build and install MCP dependencies:
   - `cd n8n-mcp && npm install && npm run build`
4. Run the bridge server:
   - `node server.js`

## Security
- Do not commit `.env` or `.mcp.json`.
- Store all keys in environment variables.

## License
MIT
