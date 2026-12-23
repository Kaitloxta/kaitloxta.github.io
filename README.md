# Software Engineering Field Notes

Open index.html locally. This distribution includes the generated pages, so no build step is needed on GitHub Pages. Place the contents at the root of software-field-notes.github.io on main with .nojekyll included. Preserve existing repository files as appropriate.

Before publishing, review the first-person essay, attribution, figure, publication date and canonical address. The date in _notes/001.md is provisional. The site has no draft filter. All files in a public repository are public.

To add a note, create _notes/002.md following 001.md. Use a single # title, ISO date, plain text lead and body, separated by blank lines. Supported Markdown subset: paragraphs, ## headings, > quotes, HTTPS links. [Figure] inserts the Jjodel infographic. Run python3 build.py (Python 3.9+). Commit source and regenerated files. Highest number appears on the homepage. Edit build.py to change author, site address or About. The homepage artwork is decorative.

Guest notes: copy assets/field-note.md to _notes/NNN.md only after acceptance. Replace the title, name, optional affiliation and prompts. Insert the actual publication date as its own paragraph immediately after the By line, before the lead. Omit the separator and affiliation for a name only. Never commit private proposals.
