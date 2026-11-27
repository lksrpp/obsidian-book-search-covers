# Book Search + Covers

An [Obsidian](https://obsidian.md/) plugin that turns your book notes into a bookshelf. Search for a book, pick it, and get a note from your own template with a sharp, high-resolution cover.

<!-- TODO: screenshot of a Bases gallery with covers -->

## Why another book search plugin?

I used [Book Search](https://github.com/anpigon/obsidian-book-search-plugin) for a while, but it's no longer maintained, and I wanted high-quality covers in my notes. The other book plugins I tried felt dated and clunky, especially on mobile. So I built one that's quick to use on desktop and phone, with covers that look good in a gallery view.

## What's different

- **Live search with covers.** Type a title, author or ISBN and results show up as you type.
- **Big covers.** 800×800 or larger, instead of the usual small thumbnails.
- **Link or download.** Keep the cover as a URL, or save it in your vault so your library works offline.
- **Your template.** You decide everything, from frontmatter to file name. Works with Templater.
- **Better covers for old notes.** Works on notes you wrote by hand or made with another plugin.
- **No duplicates.** You're asked first if a note for the book already exists.
- Desktop and mobile.

Metadata comes from Google Books or Open Library (your choice; Google Books needs a free API key). Covers come from Apple Books and Google Books. Works best with gallery views like [Obsidian Bases](https://obsidian.md/help/bases).

## Adding a new book

Find a new book and add it to your Obsidian library.

![Adding a new book note](docs/assets/new-book-note.gif)

1. Click the book ribbon icon or run the **New book note** command.
2. Type a title, an author, or both, or paste an ISBN. Results appear as you type.
3. Pick a result. The note is created from your template in your note folder and opens right away. If a note for the book already exists, you're asked first.

## Getting started

1. Install **Book Search + Covers** from [Obsidian's Community plugins](https://community.obsidian.md/plugins/book-search-covers) and enable it.
2. Optional but recommended: add a free **Google Books API key** for the richest metadata. The [step-by-step guide](https://github.com/lksrpp/obsidian-book-search-covers/blob/main/docs/google-books-api-key.md) takes about 5 minutes and needs no billing. Without a key, search uses Open Library, which works fine but has a smaller catalog and returns less metadata.
3. Open the settings: pick your note folder, your store region, and how covers are stored.

## Giving a better cover to an existing note

Already have a library? Open any book note and run the command **Fetch or replace cover for current note**.

![Replacing the cover of an existing note](docs/assets/fetch-cover.gif)

The plugin reads the note's `title` and `author` (from frontmatter, or the file name if there is none) and shows candidates from Google Books and Apple side by side.

- Each card shows title, author, year, source and the cover's size in pixels.
- Found a better image elsewhere? Paste its URL into the field at the bottom to use that instead.
- The cover is written into the note's cover property (configurable), as a link or a downloaded file.
- Works on notes from other plugins too.

## Storing covers: link or download

- **Link (default).** The remote URL goes into the note. Nothing is added to your vault, but rendering needs an internet connection.
- **Download.** The image is saved into a folder you pick and referenced locally. Works offline and moves with your vault. About 140 KB per cover at 800×800.

Set the default in settings; you can switch it for a single search.

## Customize new book notes

The built-in **Note template** works out of the box and is editable right in the settings. Prefer managing templates as notes (for example with [Templater](https://github.com/SilentVoid13/Templater))? Point the **Template file** setting at any note in your vault instead; a button next to the setting turns your current inline template into such a file, so nothing is lost when you switch. If you enabled Templater's "Trigger Templater on new file creation" setting, your commands in the template run on the new note as usual.

Templates use simple `{{variable}}` placeholders in the frontmatter, body, or title.

<details>
<summary>All template variables</summary>

| Variable | What you get |
| --- | --- |
| `{{title}}` | Book title |
| `{{subtitle}}` | Subtitle, if any |
| `{{author}}` | First author |
| `{{authors}}` | All authors, comma-separated |
| `{{authorsYamlLinks}}` | Authors as a YAML list of `[[wikilinks]]` |
| `{{description}}` | Publisher's description (body only, too long for frontmatter) |
| `{{descriptionCallout}}` | Description as a collapsed callout; `{{descriptionCallout+}}` starts it expanded; custom title via `{{descriptionCallout:My title}}` (combinable: `{{descriptionCallout+:My title}}`) |
| `{{publisher}}` | Publisher name |
| `{{publishedDate}}` | Raw publish date, e.g. 2021-05-04 |
| `{{year}}` | 4-digit publish year |
| `{{pageCount}}` | Number of pages |
| `{{isbn}}` | ISBN-13, falling back to ISBN-10 |
| `{{isbn13}}` | ISBN-13 only |
| `{{isbn10}}` | ISBN-10 only |
| `{{categories}}` | Categories, comma-separated |
| `{{categoriesYamlList}}` | Categories as a YAML list |
| `{{language}}` | Language code, e.g. `en`, `de` |
| `{{seriesName}}` | Series name, if known |
| `{{seriesNumber}}` | Number within the series, if known |
| `{{source}}` | Search provider: `google` or `openlibrary` |
| `{{cover}}` | Cover URL or vault path, per the cover storage mode |
| `{{date}}` | Note creation date, YYYY-MM-DD |
| `{{datetime}}` | Note creation date and time, YYYY-MM-DD HH:mm:ss |

</details>

## Network use and privacy

The plugin talks to `googleapis.com` (with your API key), `itunes.apple.com`, and `openlibrary.org` to fetch book data and covers. Your API key is stored locally in the plugin's `data.json` and is never sent anywhere except Google. No telemetry, no tracking.

## Thanks

- [Templater](https://github.com/SilentVoid13/Templater), the gold standard for templating in Obsidian.
- [Book Search](https://github.com/anpigon/obsidian-book-search-plugin), the plugin that inspired this one.

## Development

```bash
npm install
npm run dev     # watch build -> main.js
npm run build   # typecheck + production build
npm run lint    # eslint-plugin-obsidianmd
npm test        # vitest
```

Built with the standard Obsidian + esbuild toolchain.

## License

MIT
