# FileHost.net forum pack

Turns FileHost.net video links into the player on your forum. Every player view counts for the uploader's earnings.

Links that work: `https://filehost.net/v/CODE` (watch page) and `https://filehost.net/e/CODE` (player).

Download the latest `filehost-forum-pack-<version>.zip` from [Releases](../../releases), or get it from [Settings > Integrations](https://filehost.net/dashboard/settings/integrations) on FileHost.net.

## XenForo 2

1. Admin CP > Content > BB code media sites > Import.
2. Pick `xenforo-media-site.xml` and import.
3. Paste a FileHost.net link in a post, or use `[MEDIA=filehost]CODE[/MEDIA]`.

## phpBB 3.3

With the Media Embed extension (phpbb/mediaembed, recommended):

1. Copy `phpbb-mediaembed-filehost.yml` to `ext/phpbb/mediaembed/customsites/`.
2. ACP > Extensions > Media Embed > Manage sites: tick `filehost` and submit.
3. Pasted links play in place.

Without the extension, add a custom BBCode in ACP > Posting > BBCodes with the values from `phpbb-bbcode.txt`.

## vBulletin 5 / 6

AdminCP > Settings > BB Code Manager > Add new BB code, with the values from `vbulletin-bbcode.txt`.

## MyBB 1.8

ACP > Configuration > MyCode > Add new MyCode, with the values from `mybb-mycode.txt`. Pasted links then play in place.

## Invision Community, Discourse, WordPress and others

These read oEmbed or Open Graph tags. FileHost.net pages publish both, so a pasted link shows a preview card or the player, depending on the platform's embed settings (Discourse: add `filehost.net` to "allowed iframes").

## License

MIT. See [LICENSE](LICENSE).
