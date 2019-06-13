# Installation and Setup

## Installation
Use the Github's app section or the app URL to install the app to your repository.

### App URL
https://github.com/apps/commit-message-validator

## Setup
You would need to add a configuration file named `.validationconfig` to the root of your repository. The contents of that file will be:

```
PR_TITLE_REGEX=<PR Title Regex>
COMMIT_MESSAGE_REGEX=<Commit Message Regex>
```

## Usage
Go to the `checks` section on your PR to see the result of the check run performed by the app. It will show you the result as well as the commit messages which failed.

## Example
Let's take below regex as examples for PR title and commit messages:

```
PR_TITLE_REGEX=/((?:[a-z][a-z]+))(\d{3})(:)([a-z0-9])/i
COMMIT_MESSAGE_REGEX=/(#)(#)((?:[a-z][a-z]+))(\d{3})(:)([a-z0-9])/i
```
For above regex, the corresponding valid messages would be:

