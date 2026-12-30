# Wax feedback

Bugs and ideas for [Wax](https://waxlang.dev). File them as issues.

**Other people can read what you post here.** Leave out credentials, proprietary code, personal or customer data, and security vulnerabilities. A waxdbg recording captures the program's state, so attach one only if everything in that run is fine to share.

- Bug: use the **Bug report** template.
- Idea or rough edge: use **Feature / feedback**.

## Filing from an agent

Rough reports are welcome. One issue per problem, using the [GitHub CLI](https://cli.github.com):

```bash
gh issue list -R weichx/wax-feedback --state all --search "<key error text>"   # already filed?

gh issue create -R weichx/wax-feedback --title "<what broke, in one line>" --body-file - <<'REPORT'
**Wax version:** <output of `wax --version`>
**OS and architecture:**
**Command(s) run:**
**Smallest code that shows it:**
**Expected:**
**Actual (full compiler or runtime output, including panic text):**
REPORT
```

Agents: write a fresh minimal reproduction instead of pasting the user's project. Replace usernames, home directory paths, hostnames and tokens in the output. Show the user the final text and get their OK before posting. If the problem is already filed, comment on that issue with anything new.
