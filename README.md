# CinAI for Claude

Create images, videos and voiceovers with your [CinAI](https://cinai.tv) account, right in Claude. You can also build
CinAI Canvas workflows, stage 3D World scenes, and hand a whole brief to the CinAI agent.

You need a CinAI account. Generations use the credits on that account, and Claude tells you the cost and waits for your
yes before it starts one.

## Install

**Claude on the web or desktop**

1. Open [this link](https://claude.ai/customize/plugins/new?marketplace=cinai-tv/cinai-agent-plugin&plugin=cinai),
   or go to **Plugins → Add → Add marketplace** and enter `cinai-tv/cinai-agent-plugin`.
2. Choose **Sync**, then add the CinAI plugin.
3. Connect it and choose **Continue with CinAI** to sign in. No API key is needed.

**Claude Code**

```
/plugin marketplace add cinai-tv/cinai-agent-plugin
/plugin install cinai@cinai
```

Claude Code opens the CinAI sign-in page in your browser the first time you use a CinAI tool.

## What is included

| Skill | Use it for |
| --- | --- |
| `direct-creation` | One image, short video clip or voiceover |
| `marketing-studio` | Ad images, product videos and campaign storyboards |
| `short-drama-studio` | Scripts, character sheets and episodes with the same cast |
| `canvas-agent-workflows` | A new Canvas workflow you can open and rerun |
| `operate-cinai-canvas` | Finding, editing and running nodes on a Canvas you already have |
| `threed-world-studio` | 3D World scenes with characters, cameras and lights |

The plugin also adds one remote connector, `https://api.cinai.tv/api/mcp`. It contains no scripts or hooks and runs
nothing on your computer.

## What it sends

Prompts, settings and any reference images you ask Claude to use go to `api.cinai.tv`, under the account you sign in with.
Sign-in uses OAuth 2.1 with PKCE, so Claude never sees your CinAI password. To disconnect, remove the plugin in Claude, or
revoke the connection in your [CinAI account](https://cinai.tv/?account=apiKeys).

[Privacy](https://api.cinai.tv/privacy) · [Terms](https://api.cinai.tv/terms) · [Support](https://api.cinai.tv/support) · support@cinai.tv

## License

[MIT](LICENSE) for the files in this repository. The CinAI service has its own terms.
