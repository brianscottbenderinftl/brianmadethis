# Instructions for AI assistants working on brianmadethis.com

The owner, Brian Bender, is a history educator, not a programmer: explain what you did in plain language. Follow the working style in The Long Fuse's CLAUDE.md ("How to work with Brian").

## Publishing rule
- **Never publish directly.** Every change goes to the `sandbox` branch first; pushing it uploads a private preview at **https://brianmadethis.com/sb-f1fd7501b5c91d43/** (hidden from search engines; keep this address private). Push to `main` (the live site) only when the owner says "publish".
- `.github/workflows/deploy.yml` uploads `site/` to the IONOS folder `/brianmadethis` (main) or `/brianmadethis/sb-f1fd7501b5c91d43` (sandbox). It must never upload anywhere else on the web space: the same login reaches The Long Fuse and A House Dividing.
- Upload details live only in GitHub Secrets (`IONOS_SFTP_HOST`, `IONOS_SFTP_USER`, `IONOS_SFTP_PASSWORD`). Never ask the owner to paste them into a chat.
- Check a run: `env -u GH_TOKEN gh run list -R brianscottbenderinftl/brianmadethis -L 3`, then `gh run view <id> --log | grep "Published to the"`.

## Rules
- Plain static files in `site/` (HTML, CSS, JavaScript). Only Google Fonts load from the internet; no tracking.
- Title Case for headings, buttons and labels; sentences in sentence case.
- Never invent facts, quotations or links. Keep Brian Bender's credit (M.Ed., Ed.S., LinkedIn) visible.
- Accessibility: keyboard use, visible focus, labels, contrast of at least 4.5:1, no sideways scrolling on phones.
- Keep a dated plain-language entry in `CHANGELOG.md` for every change.
