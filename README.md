# إدارة المركز الطبي — Medical Center Management

A single-page app (`index.html`) originally built and published as a Claude artifact:
https://claude.ai/artifact/Gsc5KNdUY9Y5g2eUin2juB

## Note on data storage
The app stores its data with the Claude artifact runtime database (`claude.use('db')`).
That runtime exists only when the page is opened from its claude.ai link, so opening
`index.html` directly or from GitHub Pages shows a "database not available" message.
To run it elsewhere, replace the `S.db` calls (`collection`, `doc`, `get`, `set`,
`update`, `onSnapshot`) with another backend such as Firebase Firestore, which uses a
very similar API.
