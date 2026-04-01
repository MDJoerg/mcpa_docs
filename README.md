# MCP Server for ABAP - Docs

The MCP server for ABAP is experimental and not public at the moment. 

## General Information

### Header Basic Authentification

Most of the MCP Hosts support Basic Authentification via http headers.

Example: 
- `Authorization: Basic am9obkBleGFtcGxlLmNvbTphYmMxMjM=`. 
- `Authorization` is the header key
- `Basic <base64 encoded user:password>` is the header value

You have to encode `<user>:<password>` with a base64 encoder like notepad++ mime plugin. Or use https://www.debugbear.com/basic-auth-header-generator.



## MCP Host Configuration

### Eclipse

#### Github Co-Pilot

Open the Menu `Copilot - Edit Preferences` and go to `Model Context Protocol`. Add a new entry under "servers": { ... }.

```json
    "sap-mcp-abap-demo": {
	"url": "http://<host>:<port>/<path>?sap-client=<your client>",
	"requestInit": { 
		"headers": {
			"Authorization": "Basic <base64 encoded user:password>",
			"Content-Type": "application/json"
		}
	}
}
```

### Visual Studio Code

- Open the command palette via menu `View - Command palette...` or `Ctrl-Shift-P`. 
- Search for `MCP: Add server...`. 
- Select `http...`
- Enter the url to your SAP server: `http://<host>:<port>/<path>?sap-client=<your client>`
- Enter a mcp server id: e.g. `sap-mcp-abap-demo`
- Select `workspace` or `global usage`
- An mcp.json will be opened
- Modify the entry 

Example
```json
{
	"servers": {
		"sap-mcp-abap-demo": {
			"url": "http://<host>:<port>/<path>?sap-client=<your client>",
			"type": "http",
			"headers": {
				"Authorization": "Basic <base64 encoded user:password>"
			}
		}
	},
	"inputs": []
}
```

### N8N

- Open your n8n workflow with a default `AI Agent` template. 
- Add a tool `MCP Client Tool`
- Configure the MCP client tool:
    - Endpoint: `http://<host>:<port>/<path>?sap-client=<your client>`
    - Server Transport: `HTTP Streamable`
    - Authentification: `Header Auth`
    - Credential for Header Auth: select existing or create a new credential:
        - Name: `Authorization`
        - Value: `Basic <base64 encoded user:password>`
        - set a node title (top left)
    - Tools to Include: set `All` or switch to other option and configure the available tools 
    - Test possible with `Execute step`
