# Github-Users

Search a GitHub username and see that user's avatar and public repositories.

Enter a GitHub username in the search box and the app looks the user up through the
GitHub API, then shows their avatar, login name, and a list of links to their repos.

## Tech stack

- Node.js + Express 4
- EJS templates
- node-fetch for GitHub API calls
- dotenv for configuration

## Run it locally

You need Node.js and npm installed. The repo does not pin a Node version
(no `engines` field in `package.json`).

```sh
git clone https://github.com/Jonahmallard/Github-Users.git
cd Github-Users
npm install
```

Create a `.env` file in the project root with a GitHub personal access token.
The app sends it to the GitHub API (`Authorization: token ...` in `routes/index.js`)
to avoid the low unauthenticated rate limit. No scopes are needed for reading
public profiles and repos:

```sh
GITHUB_TOKEN=your_token_here
```

Then start the server:

```sh
npm start
```

Open http://localhost:3000 in your browser, type an existing GitHub username,
and click **Go!**. To use a different port, set `PORT` (for example `PORT=3001 npm start`).

There is no database and no build step.

## How it works

- `GET /` shows the search form.
- `GET /?username=<name>` fetches `https://api.github.com/users/<name>`, follows the
  `repos_url` from that response, and renders the avatar, login, and repo links.
- `/users` is leftover Express scaffold and just returns a placeholder response.

## Screenshots

![Github Users](screenshots/github-users.png)
