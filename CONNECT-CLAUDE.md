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
