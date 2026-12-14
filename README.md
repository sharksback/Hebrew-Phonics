# Hebrew Phonics

A personal, installable Hebrew phonics study app inspired by *L'shonee, Part 1* (KTAV Publishing House). It focuses on decoding Hebrew letters, vowel marks (nikkud), syllables, and words rather than vocabulary or grammar.

## AI disclosure

This project is directed by the repository owner and developed with substantial assistance from OpenAI's ChatGPT. AI was used to generate and modify the application code, interface, practice exercises, documentation, and automated tests. The study sequence is based on textbook pages supplied by the owner. AI-generated material may contain errors, especially in pronunciation and transliteration; the textbook and qualified instructors remain the authoritative study references. This is an independent project, not an official KTAV product or endorsement.

## Installation and use

Open the GitHub Pages site at https://sharksback.github.io/Hebrew-Phonics/ in Chrome on Android, then select **Install app** or **Add to Home screen** in the Chrome menu. The site must be deployed first.

The app includes cumulative lessons, randomized checks, read-aloud practice, listening practice (requires a compatible Hebrew speech voice), and mistake review. Progress is saved locally on the device. Export a backup before clearing browser data or moving to another device. Do not upload personal progress backups to this public repository.

## Deployment and updates

Enable Settings > Pages > Deploy from a branch > main > / (root). Keep the site URL, manifest ID, start URL, storage key and existing lesson/question IDs stable. Bump the version in sw.js whenever app assets change, and commit releases together. Once installed and cached, practice works offline; audio depends on device voice availability. Updates are offered in the app when a new service worker is ready.
