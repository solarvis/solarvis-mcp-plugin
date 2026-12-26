# solarVis

Connects Claude to a solarVis account. solarVis is the software solar installers use to manage customers and sell systems: a CRM for leads, contacts and pipelines, and a design tool that turns a roof into a priced proposal.

## What it does

The plugin adds one remote MCP server, `https://mcp.solarvis.co/mcp`. Through it Claude can search and read leads, contacts, projects, designs, proposals, tasks and appointments, and change them when you ask.

A change is never saved on the first call. The tool returns a plan of what would change, Claude shows it to you, and the change is applied only after you agree.

## Installing

In Claude Code 2.1.275 or later:

```
/plugin install solarvis --marketplace solarvis/solarvis-mcp-plugin
```

## Signing in

The first use opens the solarVis sign-in page in your browser. You choose what the connection may read and write. Your company needs a solarVis subscription that includes API and integrations.

## Data

The plugin holds no code that runs on your machine. Requests go from Claude to `mcp.solarvis.co` with the access token of the user who signed in, and a tool returns only what that user may see in solarVis. Nothing is sent anywhere else.

## Support

Contact solarVis at https://solarvis.co/company/contact.

## License

Apache-2.0, see `LICENSE`.
