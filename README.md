# ai-pair-playbook

Practical notes, checklists and templates for writing code **with** an AI assistant without losing control of the codebase.

I wrote these notes while building [brdocs](https://github.com/srmatheusbr221/brdocs), [envguard](https://github.com/srmatheusbr221/envguard) and [mdlinks](https://github.com/srmatheusbr221/mdlinks). They collect the habits I want to keep (and the checks I want other contributors to apply to my own code).

This is not a prompt collection that promises 10x anything. It's a small set of habits, plus copy-pasteable files. It's young, so expect it to change as more real experience gets added to the [failure log](docs/06-failure-log.md).

## What's inside

| Read this | When |
| --- | --- |
| [01 - When to reach for AI (and when not to)](docs/01-when-to-reach-for-ai.md) | before you start a task |
| [02 - Prompting that works](docs/02-prompting-that-works.md) | while you write the request |
| [03 - Reviewing AI-written code](docs/03-reviewing-ai-code.md) | before you commit anything |
| [04 - Saying you used AI](docs/04-disclosing-ai-use.md) | before you open a PR or publish a project |
| [05 - Writing an AGENTS.md](docs/05-agents-md-guide.md) | when you set up a repo for assistants |
| [06 - Failure log](docs/06-failure-log.md) | when you want to see what went wrong for real |
| [07 - Reviewing AI-written tests](docs/07-reviewing-ai-written-tests.md) | when a test passes and you want to know which bugs it catches |

Templates you can copy:

- [`templates/AGENTS.md`](templates/AGENTS.md): instructions file for coding assistants
- [`templates/pr-ai-disclosure.md`](templates/pr-ai-disclosure.md): a short block for PR descriptions
- [`templates/prompts/`](templates/prompts): prompts for turning a bug into a test, explaining a diff and refactoring under tests

## The short version

1. **You own the result.** If you can't explain a line in review, it doesn't go in.
2. **Tests first, then code.** Ask for the failing test, read it, *then* ask for the fix. A test the assistant wrote after the code usually mirrors the code's mistakes.
3. **Small steps.** One behaviour per request. Big prompts give big diffs you won't read properly.
4. **Run it.** "It compiles" and "the assistant says it works" are not evidence.
5. **Say so.** Tell reviewers and users when AI helped. It costs nothing and makes reviews better.

## Contributing

Notes from your own experience are the most useful thing here, especially things that **didn't** work. See [CONTRIBUTING.md](CONTRIBUTING.md). Open an issue before writing a whole new chapter.

## License

[MIT](LICENSE). Copy the templates freely.
