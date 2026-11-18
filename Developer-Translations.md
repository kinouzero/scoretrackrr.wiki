# App translations and Weblate

Scoretrackrr ships complete English and French catalogs. The default preference is Follow device. The primary device language is matched against bundled catalogs (for example,fr-CA → fr and en-GB → en); unsupported languages fall back to English. Settings → Language can select a manual language or return to Follow device without reloading or clearing matches. The choice is stored in IndexedDB, follows changes across tabs and survives offline reload. It is a device preference, excluded from JSON backups; importing a backup keeps the destination device's language.

## Catalog contract

- `src/lib/i18n/locales/en.json` is the English source of truth.
- `src/lib/i18n/locales/fr.json` is the complete French translation.
- Each catalog uses the [Weblate Format.JS JSON format](https://docs.weblate.org/en/latest/formats/formatjs.html), supported since Weblate 5.4. Entries contain `defaultMessage` and optionally an English `description` for translators.
- Stable semantic IDs identify messages. Keep IDs and named ICU parameters unchanged when translating. Use ICU `plural` and `select` branches; always retain `other`. Weblate applies its ICU MessageFormat check. These are ICU messages within one JSON value, rather than separate JSON plural keys.
- Messages are plain text. Svelte escapes their output; HTML in translations does not create markup. Never put executable expressions or translation-service credentials in catalogs.
- `intl-messageformat` (BSD-3-Clause) formats ICU messages locally. No translation service, CDN or Weblate request is made by the app.
- `bindings.ts` preserves the typed label/message API used by components. `state.svelte.ts` provides reactive language selection; `presentation.ts` localizes built-in captions without changing persisted rules, IDs or user-created names. Date and number presentation follows the selected locale.

Example source entry:

```json
{
  "timesUp.cards": {
    "defaultMessage": "{n} {n, plural, one {card remaining} other {cards remaining}}",
    "description": "Number of physical cards still available in the current Time’s Up! round."
  }
}
```

## Configure a Weblate component

Create a component on the Weblate instance of your choice using these settings:

| Setting                        | Value                                                             |
| ------------------------------ | ----------------------------------------------------------------- |
| Repository                     | `https://github.com/kinouzero/scoretrackrr.git`                   |
| Branch                         | `master` (or the branch containing these files after publication) |
| File format                    | **Format.JS JSON file** (`formatjs`)                              |
| File mask                      | `src/lib/i18n/locales/*.json`                                     |
| Monolingual base language file | `src/lib/i18n/locales/en.json`                                    |
| Source language                | English (`en`)                                                    |
| Template for new translations  | Leave empty                                                       |

The base-file, file-mask and empty-template settings follow the official format documentation linked above. Enable ICU checks and preserve JSON formatting. Configure Git write access or pull requests in Weblate according to your repository workflow; this repository contains no credentials, connected component, webhook or automatic publication.

Translate French or add another language in Weblate, then retrieve its changes through Git/pull requests. New languages need only a catalog such as `es.json` or `pt_BR.json`; BCP 47 tags and Weblate underscore-separated region tags are accepted. Names normalize to canonical tags (`pt-BR`), and duplicate normalized language files are rejected. Native language names appear automatically in Settings after rebuilding. All catalogs are bundled and cached offline.

New community catalogs may be incomplete. Missing keys and empty messages fall back to the English source, using English plural rules for that message. Unknown saved languages fall back to English. Regional tags first try an exact catalog, then parent tags. A device language unavailable in the catalogs uses English; secondary browser-language preferences are not substituted. English and French must remain complete. Do not copy English text into untranslated entries merely to make a catalog appear complete.

## Contributor checks

```bash
pnpm check:i18n
pnpm check
pnpm lint
pnpm test
pnpm build
pnpm test:e2e --workers=4
```

`check:i18n` validates filenames, duplicate languages, Format.JS entry shape, known IDs, ICU syntax and parameter parity with English. It requires complete English/French catalogs while allowing partial new languages. It runs as part of `check` and `build`, including CI. Adding an app message requires its English/French entries and the relevant typed binding; translating an existing message never requires a source-code edit.

Browser coverage checks fresh device defaults (fr-CA,en-GB and de-DE), automatic versus manual mode, language/visibility changes with open forms, unsupported-language fallback, failed-write rollback/retry, offline selection/reload, cross-tab updates, document language, preserved user names, translated controls and English gameplay. No detected language is automatically persisted as an explicit choice. Existing manual preferences stay intact; no schema migration or data reset is required. The default theme already follows the device through CSS prefers-color-scheme, including live changes; explicit light/dark choices remain available. Physical-device installation and assistive-technology review remain separate acceptance work.
