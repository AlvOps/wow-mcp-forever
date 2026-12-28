# Contributing

Thanks for looking at wow-mcp-forever. This is a small project, so the
process is light.

## Reporting a bug

Open an issue with:

- What you asked the server (tool name and arguments, if you have them)
- What you expected and what you got instead
- Your Node.js version and how you run the server (stdio, HTTP, Docker)
- The output of `npm run selftest`, if the problem is about Wowhead data

Wowhead changes its pages without notice, so "this used to work" reports with
a concrete example are especially useful.

## Sending a change

1. Fork the repo and create a branch.
2. Make your change. Keep it focused: one fix or feature per pull request.
3. Run the checks before opening the PR:

   ```bash
   npm install
   npm run lint   # type-check
   npm test       # offline tests against a fake Wowhead
   ```

4. If your change touches how Wowhead pages are read, also run
   `npm run selftest` against the real site and mention the result in the PR.

## Style

- TypeScript, ES modules, no new runtime dependencies without a good reason.
- Comments explain *why*, especially around Wowhead's WAF behaviour, which is
  easy to break by accident.
- Documentation and README changes are welcome on their own; if the install
  instructions stop working, that is a bug.
