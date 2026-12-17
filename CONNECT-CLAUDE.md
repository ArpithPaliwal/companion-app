# Connect Claude (Desktop, phone, web) to the Companion tablet

The tablet syncs to the Learning Galaxy backend. Claude controls the tablet through that backend's MCP server.

MCP URL: https://learning-galaxy-arpit.netlify.app/api/mcp?key=YOUR_GALAXY_API_KEY
(Your key is GALAXY_API_KEY in %LOCALAPPDATA%\learning-galaxy\galaxy.env. Never put it in a public repo.)

## Option A: Claude Desktop, phone or claude.ai (remote connector)
1. Settings > Connectors > Add custom connector.
2. Name: Companion. URL: the MCP URL above with your real key.
3. Save. Claude can now use these tools:
   companion_get (read tasks, trackers, alarms, routines, saved), companion_task_add, companion_task_done, companion_tracker_mark,
   companion_command (makes the tablet act: "play mantra", "volume 30", "say good night", "set alarm for 6 30 am", "create counter water"),
   companion_inbox / companion_inbox_ack (tablet side), companion_save (tablet side).
4. Try: "Use Companion to add a task: call the dentist, and make the tablet say good night."
The same connector, added once on claude.ai, also shows up in the Claude phone app.

## Option B: Claude Desktop with the local server (no URL)
Edit claude_desktop_config.json (Settings > Developer > Edit Config) and add:
{
  "mcpServers": {
    "companion": {
      "command": "node",
      "args": ["C:\Users\arpit\learning-galaxy\scripts\galaxy-mcp.mjs"]
    }
  }
}
It reads its keys from %LOCALAPPDATA%\learning-galaxy\mirror.env. Restart Claude Desktop. (PC must be on for this one.)

## Tablet side
Tablet app > Settings > Sync key = the same GALAXY_API_KEY. The tablet pulls changes every 8 seconds and runs queued commands.

## Jarvis -> Claude on the tablet (Companion-only)
Use THIS URL for the connector in the Claude app on the tablet. It exposes only the 5 tablet tools (no notes, no Atlas, nothing else):
https://learning-galaxy-arpit.netlify.app/api/mcp-companion?key=YOUR_GALAXY_API_KEY
Tools: companion_get, companion_task_add, companion_task_done, companion_tracker_mark, companion_command, companion_apply (edit/remove/replace anything).
In the tablet's Claude app: Settings > Connectors > add it as "Companion", and switch off every other connector for these chats (or make a Claude Project called "Companion" whose instructions are the text below and keep only this connector enabled).

Project instructions (paste):
You control ONE app: Companion, a wall-mounted voice tablet. Use only the Companion tools. Run actions with companion_command (it is run like a spoken command: play mantra, volume 30, set alarm for 6 30 am, create counter water, search youtube for ..., save this) and speak with companion_command "say ...". If a request needs live internet info, search the web, then say the short answer on the tablet. Never use other connectors or apps for these requests. Always end with a one-sentence "say ..." confirmation.

How Jarvis triggers it: Claude's app cannot hear the wake word. The Companion app does. Open questions (and anything starting "ask Claude ...") are handed to the Claude app with a ready-made prompt (intent link, prompt also copied to the clipboard). Because Claude then comes to the front, use Samsung pop-up view / split screen so Companion stays visible and keeps listening. Voice switches: "use Claude for open questions", "use Gemini".
