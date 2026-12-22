# Contributing

Open an issue before you write code, and say which command and which cloud it is about.

For a change to a script:

- One file for each command and cloud, named like `recon_aws.sh`.
- `local` for variables, quotes around every expansion, and `log_finding` for what is found.
- A command that changes an account respects `--dry-run` and says what it would do.
- Test it in an account made for testing, and say in the pull request where you tested it.

Corrections to the text, and notes on what each command leaves in the logs of the defender, are welcome too.

By taking part you accept the [Code of Conduct](CODE_OF_CONDUCT.md).
