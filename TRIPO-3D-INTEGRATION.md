# Tripo Studio 3D integration

This change adds Tripo Studio as a second MCP service alongside the existing PowerTokens video-generation tools. It does not replace or modify the existing video engine.

## What this enables

After Tripo OAuth authorization, an MCP-compatible desktop agent can use Tripo Studio tools to:

- Generate 3D assets from text prompts or reference images.
- Refine meshes and generate PBR materials.
- Auto-rig supported characters and prepare animation workflows.
- Track asynchronous jobs and export supported formats such as GLB and FBX.
- Keep reusable 3D assets available for later video/storyboard work.

Exact tools and plan-gated operations are determined by the connected Tripo Studio account.

## Connect both services in Cursor

The repository includes `.cursor/mcp.json` with two entries:

- `video-studio`: launches this repository's existing local MCP adapter.
- `tripo`: connects to the official Tripo Studio MCP endpoint over Streamable HTTP.

1. Install the optional MCP dependency into the Python environment used by Cursor:

   ```sh
   python -m pip install -r requirements-mcp.txt
   ```

2. Open this repository as a Cursor workspace.
3. Open Cursor's MCP settings and authenticate the `tripo` server. The Tripo endpoint uses OAuth 2.1 Dynamic Client Registration; do not add an API key or a fixed Client ID.
4. Complete Tripo sign-in in the browser and confirm that `tripo` is connected.
5. Reload the Cursor window if the tools do not appear immediately.

The local video adapter may also require the PowerTokens API key configured by the existing application. Tripo authorization is separate and does not require that key.

## Example workflow

Once both MCP servers are connected, ask your agent to:

1. Generate a character in Tripo from a text description or supplied reference image.
2. Apply PBR materials and auto-rig the character when supported.
3. Export a GLB or FBX asset and save it to the project's asset folder.
4. Use the exported asset as a reference/input in your downstream 3D, animation, or video workflow.

Do not assume a Tripo asset is automatically inserted into a generated video. The exported model is an asset; scene assembly, rendering, and video generation remain separate steps.

## Official Tripo resources

- MCP endpoint: https://msapi.tripo3d.ai/mcp
- MCP source and install guide: https://github.com/Tripo-Developer/Tripo-Studio-MCP
- Tripo Studio: https://studio.tripo3d.ai/

## Important

- Tripo generation, refinement, rigging, and export may consume credits or depend on account-plan eligibility. Review the credit rules in the official Tripo MCP repository before running paid operations.
- Never commit OAuth tokens, browser credentials, API keys, or signed asset URLs.
- This integration is an MCP-client configuration. It exposes both services to a compatible agent; it does not embed a native 3D viewport inside the Tkinter desktop UI.
