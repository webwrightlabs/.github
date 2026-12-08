# Contributing

Thank you for wanting to improve a Webwright Labs project.

## Before you start

- **Bugs:** open an issue with the steps to reproduce, what you expected and what happened.
- **Ideas:** open an issue first, so we can agree on the approach before you write code.
- **Security problems:** follow [SECURITY.md](SECURITY.md) instead of opening an issue.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep each pull request to one change.
3. Run `npm test` and `npm run verify` (where the repository has them) and make sure both pass.
4. Add a failing and a corrected example for any new finding, the way the existing ones are written.
5. Never include client code, client names or real client domains. Use reserved example hosts such as `example.com`.
6. Describe what changed and why in the pull request.

## Standards

- User interface code meets WCAG 2.2 Level AA and works with a keyboard alone.
- No new runtime dependency without a reason written in the pull request.
- Plain, clear writing in documentation.

## Code of conduct

Be respectful and constructive. We follow the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). Report unacceptable behaviour to hello@webwrightlabs.com.

## Licence

By contributing, you agree that your contribution is licensed under the repository's licence.
