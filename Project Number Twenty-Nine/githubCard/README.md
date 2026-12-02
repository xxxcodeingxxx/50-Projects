<p align="center"><img src="./assets/imgs/profile-card-banner.png" width="100%" alt="GitHub Profile Card — a cobalt developer ID with five repository tabs"></p>

# 🪪 GitHub Profile Card

Look up a GitHub username and meet the developer behind the handle. The profile card pairs their public identity with up to **five of their newest public repositories**, each linked to its project on GitHub.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square) ![CSS3](https://img.shields.io/badge/CSS3-175AC8?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square) ![Axios](https://img.shields.io/badge/Axios-671DDF?style=flat-square) ![GitHub REST API](https://img.shields.io/badge/GitHub-REST_API-24292F?style=flat-square)

## 🔎 From handle to card

1. **Search** by account handle. Try `octocat`.
2. **Meet the developer.** The card uses the public avatar and display name. If the display name is empty, the handle doubles as the title.
3. **Explore their work.** Open a repository straight from the card. Accounts with fewer than five public repositories show the ones available.

## ⚡ Inside the lookup

Axios makes two requests for the same handle. The profile supplies the identity at the top of the card, and the repository list supplies the links below it.

| Card element        | GitHub REST endpoint          | Fields used                               |
| ------------------- | ----------------------------- | ----------------------------------------- |
| 🪪 Identity         | `GET /users/{username}`       | `avatar_url`, `name`, `login`, `html_url` |
| 📚 Repository links | `GET /users/{username}/repos` | `name`, `html_url`, `created_at`          |

### Fetch the card data

With Axios loaded, the two requests can run together.

```js
async function fetchProfileCard(username) {
  const handle = username.trim();
  if (!handle) throw new Error('Enter a GitHub username.');

  const url = `https://api.github.com/users/${encodeURIComponent(handle)}`;
  const [profile, repos] = await Promise.all([
    axios.get(url),
    axios.get(`${url}/repos`, {
      params: { type: 'owner', sort: 'created', direction: 'desc', per_page: 5 }
    })
  ]);

  return {
    name: profile.data.name || profile.data.login,
    handle: profile.data.login,
    avatar: profile.data.avatar_url,
    profileUrl: profile.data.html_url,
    repositories: repos.data
  };
}
```

> 💡 **What counts as “latest”?** This card sorts public repositories by creation date. Pushing a new commit to an older project leaves its place in the list unchanged.

[GitHub user endpoint](https://docs.github.com/en/rest/users/users#get-a-user) · [Repository endpoint](https://docs.github.com/en/rest/repos/repos#list-repositories-for-a-user) · [Axios documentation](https://axios-http.com/docs/intro)

## 🎨 Use the matching favicon

Keep the `assets/` folder alongside this README. For an `index.html` in the repository root, add these tags inside `<head>`.

```html
<link rel="icon" href="./assets/icons/favicon.ico" sizes="16x16 32x32 48x48" />
<link
  rel="icon"
  href="./assets/icons/favicon.svg"
  type="image/svg+xml"
  sizes="any"
/>
<link rel="apple-touch-icon" href="./assets/icons/apple-touch-icon.png" />
```

## ✍️ Credits

**GitHub Profile Card** by **John Downs**. The README and original visual assets are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). See [ATTRIBUTION.md](ATTRIBUTION.md) for a ready-to-copy credit.
