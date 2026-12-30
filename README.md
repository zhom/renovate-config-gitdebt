# renovate-config-gitdebt

A [Renovate](https://docs.renovatebot.com) preset that adds a badge for the source repository of each dependency to the update pull request. The badge shows the recent commits and links to the star history and health of the repository on [gitdebt.com](https://gitdebt.com).

![The update table of a Renovate pull request. The last column has the badge of withastro/astro: actively maintained, 148 commits in 30 days.](assets/pull-request.png)

[An example pull request](https://github.com/zhom/renovate-config-gitdebt/pull/2)

## Use

Add the preset to `renovate.json`, after `config:recommended`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended", "github>zhom/renovate-config-gitdebt"]
}
```

For the star history chart in the pull request of each major update, add the second preset too:

```json
"extends": [
  "config:recommended",
  "github>zhom/renovate-config-gitdebt",
  "github>zhom/renovate-config-gitdebt:chart"
]
```

There is no app to install and no key.

## What it shows

- A repository with commits in the last 30 days gets the "actively maintained" badge with their number. Each other repository gets its stars and forks.
- A dependency whose source is not on GitHub has an empty cell.
- The table keeps Renovate's own columns. If you set `prBodyColumns` yourself, add `"Repository"` to your list.

Images in a pull request load through GitHub's image proxy, so gitdebt sees the name of the repository and not the reader.

## Star History

<a href="https://gitdebt.com/zhom/renovate-config-gitdebt?ref=readme">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.gitdebt.com/api/repos/zhom/renovate-config-gitdebt/chart.svg?theme=dark&animate=1" />
    <img alt="Cumulative GitHub stars for zhom/renovate-config-gitdebt over time" src="https://api.gitdebt.com/api/repos/zhom/renovate-config-gitdebt/chart.svg?theme=light&animate=1" />
  </picture>
</a>

## Contributors

<a href="https://gitdebt.com/zhom/renovate-config-gitdebt?ref=readme">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.gitdebt.com/api/repos/zhom/renovate-config-gitdebt/stats/contributors.svg?theme=dark&animate=1" />
    <img alt="Everyone who has landed commits in zhom/renovate-config-gitdebt, ranked by commit count" src="https://api.gitdebt.com/api/repos/zhom/renovate-config-gitdebt/stats/contributors.svg?theme=light&animate=1" />
  </picture>
</a>

## License

[MIT](LICENSE)
