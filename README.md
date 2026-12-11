# Stardust

The TalkHalifax home tablet: a device that runs the TalkHalifax experience full screen. Built by Matt and his agent team,
alongside [TalkHalifax](https://github.com/TalkHalifax/talkhalifax).

Status: the agent team and its guard are set up. What it's built with is being written up in
[docs/TOOLCHAIN.md](docs/TOOLCHAIN.md).

## Setup on a Mac

1. Install the tools with [Homebrew](https://brew.sh):

   ```sh
   brew install git gh node@22
   brew link --overwrite node@22
   gh auth login
   ```

   Use Homebrew's Node rather than nvm: the Claude desktop app may not see nvm's `node`, and then the agent guard
   refuses every agent's tools.
2. Clone and check:

   ```sh
   gh repo clone TalkHalifax/stardust
   cd stardust
   npm test
   ```

   All of the guard's tests should pass.
3. Open the folder in Claude Code. Your main session is the orchestrator, Maeve Sinclair: she reads `CLAUDE.md` and
   [docs/ORCHESTRATOR.md](docs/ORCHESTRATOR.md), and her first job is to go through the toolchain with you.

## Docs

- [CLAUDE.md](CLAUDE.md): the rules
- [docs/TEAM.md](docs/TEAM.md): the agent team
- [docs/ORCHESTRATOR.md](docs/ORCHESTRATOR.md): the orchestrator
- [docs/TOOLCHAIN.md](docs/TOOLCHAIN.md): what Stardust is built with
