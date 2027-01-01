# 🤖 AI Code Review Bot

A bot that reviews GitHub pull requests using Google's Gemini API.

I built it to learn GitHub Actions and APIs as a Software Engineering student at CBNU, with help from AI tools.

## How it works

1. A pull request is opened or updated
2. GitHub Actions collects the code changes (diff)
3. The diff is sent to Gemini for review
4. The bot posts the feedback as a comment

## Tech used

- GitHub Actions
- Gemini API
- Bash, `curl` and `jq`

## Setup

1. Copy `.github/workflows/bot.yml` into your repository
2. Create a Gemini API key in Google AI Studio
3. Add it as a repository secret named `GEMINI_API_KEY`
4. Open a pull request

## What I learned

- Working with branches and pull requests
- Storing API keys safely as secrets
- Reading workflow logs to fix errors, such as a `403` caused by a missing key

## Limitations

- Only reads the first 20,000 bytes of a diff
- The AI can miss bugs or make mistakes
- Code changes are sent to Google, so avoid private or sensitive code
- Does not work on pull requests from forks

## Next steps

- [ ] Comment on the exact line with the bug
- [ ] Rewrite the script in JavaScript
- [ ] Test with 20 buggy examples and measure accuracy
