# FileHost.net forum pack

Shows FileHost.net videos in the player on your forum. Every player view counts for the uploader's earnings.

Links that work: `https://filehost.net/v/CODE` (watch page), `https://filehost.net/d/CODE` (download page) and `https://filehost.net/e/CODE` (player).

| Forum | A pasted link becomes a player | File |
|---|---|---|
| XenForo 2 | Yes | `xenforo-media-site.xml` |
| phpBB 3.3 with Media Embed | Yes | `filehost.yml` |
| phpBB 3.3 without it | No, use `[filehost]CODE[/filehost]` | `phpbb-bbcode.txt` |
| vBulletin 5 and 6 | No, use `[filehost]CODE[/filehost]` | `vbulletin-bbcode.txt` |
| MyBB 1.8 | Yes | `mybb-mycode.txt` |

Download the latest `filehost-forum-pack-<version>.zip` from [Releases](../../releases), or get it from [Settings > Integrations](https://filehost.net/dashboard/settings/integrations) on FileHost.net.

## XenForo 2

1. Admin CP > Content > BB code media sites > Import.
2. Pick `xenforo-media-site.xml` and import.
3. Paste a FileHost.net link in a post, or use `[MEDIA=filehost]CODE[/MEDIA]`.

## phpBB 3.3

With the Media Embed extension (phpbb/mediaembed, recommended):

1. Copy `filehost.yml` to `ext/phpbb/mediaembed/collection/sites/`. Keep the file name.
2. ACP > General: purge the cache.
3. ACP > Posting > Media Embed > Manage sites: tick `FileHost.net` and submit.
4. Pasted links play in place, in new posts.

Copy the file again after an update of the extension. Do not add the BBCode below as well: a BBCode named `filehost` switches the site off.

Without the extension, add a custom BBCode in ACP > Posting > BBCodes with the values from `phpbb-bbcode.txt`. Posts then need the `[filehost]` tag; pasted links stay links.

## vBulletin 5 / 6

AdminCP > Settings > BB Code Manager > Add new BB code, with the values from `vbulletin-bbcode.txt`. Posts need the `[filehost]` tag; pasted links stay links.

## MyBB 1.8

ACP > Configuration > MyCode > Add new MyCode, twice, with the values from `mybb-mycode.txt`. Pasted links then play in place.

## Invision Community, Discourse, WordPress and others

These read oEmbed or Open Graph tags. FileHost.net pages publish both, so a pasted link shows a preview card or the player, depending on the platform's embed settings (Discourse: add `filehost.net` to "allowed iframes").

## License

MIT. See [LICENSE](LICENSE).
