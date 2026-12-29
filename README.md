# Wabee MCP server for WhatsApp

Work with your business's WhatsApp chats and contacts by asking your AI assistant.

[Wabee](https://wabee.chat) is a shared WhatsApp inbox for teams, built on the official WhatsApp Business Platform. This MCP server connects your Wabee workspace to Claude, ChatGPT, Gemini, Grok, Cursor and other assistants that support remote MCP servers. Ask in plain words, and the assistant reads a chat, looks up a contact, sends a reply or an approved template, or tells you how a campaign did.

**Server address:** `https://api.wabee.chat/mcp`

You sign in to Wabee in your browser and choose one workspace, so there is no API key to copy.

The server is hosted by Wabee. There is nothing to download, build or run: this repository holds the setup guide and the listing files. The full documentation is at [wabee.chat/developers/mcp](https://wabee.chat/developers/mcp).

## What you can ask

- "Read my WhatsApp chat with Emma Wilson and tell me in two sentences where we are."
- "Show my Wabee contacts tagged `vip`."
- "Which of my WhatsApp templates are approved, and what does each one need?"
- "Send the `booking_reminder` template to +14155550123 and tell me if it was delivered."
- "Compare my last three campaigns by delivered, read and clicked."

There are more examples on the [WhatsApp MCP page](https://wabee.chat/features/whatsapp-mcp).

## Before you start

- A Wabee workspace with a connected WhatsApp number, on the Starter plan or higher, or in the [free trial](https://wabee.chat/pricing).
- To be an owner or admin of that workspace.
- An assistant that supports remote MCP servers.

## Connect

The steps are the same everywhere: add the server address, sign in to Wabee, choose the workspace and click **Connect**.

### Claude

Open [Wabee in Claude's directory](https://claude.ai/directory/wabee), add it and connect. The [Claude guide](https://wabee.chat/integrations/claude) has examples.

### Claude Code

```bash
claude mcp add --transport http wabee https://api.wabee.chat/mcp
```

Then type `/mcp` in Claude Code and choose **wabee** to sign in.

### ChatGPT

1. Open [Plugins](https://chatgpt.com/plugins) on the web, click **Add** and choose **Add custom MCP server**.
2. Enter `Wabee` as the name and `https://api.wabee.chat/mcp` under **Connection**. Leave **OAuth** as it is, tick the note and click **Create as a plugin**.
3. Install it and connect.

### Gemini

In Gemini on the web, open **Connectors**, click **Custom** and enter the server address. See the [Gemini guide](https://wabee.chat/integrations/gemini).

### Grok

Open [Connect Apps](https://grok.com/connectors), click **Add a custom connector**, enter `Wabee` and the server address, and click **Add MCP**. See the [Grok guide](https://wabee.chat/integrations/grok).

### Grok Bot

Open [Wabee for Grok Bot](https://x.ai/bot/plugin/100588385), click **Add to Grok Bot** and sign in to Wabee.

### Cursor

Open [Wabee in Cursor's marketplace](https://cursor.com/marketplace/cursor/wabee), click **Add to Cursor** and sign in to Wabee. Or type `/add-plugin wabee` in Cursor's chat. The [developer docs](https://wabee.chat/developers/mcp) have every step.

### Other assistants, with an API key

If your assistant can't sign in in a browser, create a key in Wabee under **Developers → API** and send it as a bearer token:

```json
{
  "mcpServers": {
    "wabee": {
      "type": "http",
      "url": "https://api.wabee.chat/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## Tools

| Tool | What it does | Changes something? |
| --- | --- | --- |
| `get_account` | Your workspace, plan and WhatsApp numbers | No |
| `list_templates` | Approved templates, with their text and the values to fill in | No |
| `send_template` | Send a template to one person | Sends a message |
| `send_message` | Send a text, a file or reply buttons, within 24 hours of the customer's last message | Sends a message |
| `get_message_status` | Whether a message was delivered and read | No |
| `read_chat` | The latest messages in a chat | No |
| `update_chat` | Assign, close or reopen a chat | Yes |
| `find_contacts` | Find contacts by phone, email, name or tag | No |
| `save_contact` | Add or update a contact | Yes |
| `list_choices` | Your tags, custom fields, team or segments | No |
| `list_sequences` | See your drip sequences | No |
| `add_to_sequence` | Add a contact to a drip sequence | Starts messages |
| `remove_from_sequence` | Take a contact off a drip sequence | Yes |
| `list_campaigns` | Your latest campaigns | No |
| `get_campaign` | The results of one campaign | No |

An assistant can't start a campaign or delete a contact through this server.

## Good to know

- **Messages go to real people and can't be taken back.** Use an assistant that asks before each action, or ask for a draft first.
- **WhatsApp's rules apply.** People who opted out can't be messaged. Outside the 24-hour window, only approved templates can be sent.
- **Customers write the chats.** A message could try to trick the assistant, so check what it does before you let it work alone.
- **One workspace per connection.** You can disconnect it at any time in Wabee under **Developers → API**.

## Help

- [Documentation](https://wabee.chat/developers/mcp) and [API reference](https://wabee.chat/developers/api-reference)
- [Security](https://wabee.chat/security), [privacy policy](https://wabee.chat/privacy) and [terms](https://wabee.chat/terms)
- Questions: support@wabee.chat

## License

The files in this repository are under the [MIT License](LICENSE). The Wabee service has its own [terms](https://wabee.chat/terms).
