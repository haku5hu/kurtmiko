# Working on kurtmiko.com

Kurt Mikolajczyk is a Sydney-based musician and interaction designer. This is his personal website. The aim is to help visitors understand his work, see and hear examples, and get in touch.

## How the site works

Each HTML file is a complete page. Edit the text in its `<body>` and the browser tab title in its `<head>`. Links are written by hand. There is no shared template, build step, package manager, or application server. Saving a file and refreshing the browser is enough to see a local change.

## Where to edit

| File | What visitors see |
| --- | --- |
| `index.html` | Home page with links to About, Music, Projects and Contact. Start here to change the main navigation. |
| `about.html` | First-person biography covering music, creative technology and research and a link to `data/CV_Kurt_Mikolajczyk.pdf`. Keep that filename when replacing the CV or update the link too. |
| `music.html` | First-person introduction to Kurt’s saxophone, performance and recording work, plus the shared Petersham studio. No listening examples yet. |
| `projects.html` | A Projects heading and a Home link. The browser tab says “Research”. The project names in the HTML comment are working notes, visible in the source only. |
| `contact.html` | Email spelled out in words and an Instagram handle, both plain text. Check with Kurt before making the email machine-readable. |

Two more pages have direct URLs but no link from home. Treat them as public whenever the whole directory is served.

- `teaching.html` contains placeholder copy.
- `other.html` links to a missing `projects/Noise_Demo/index.html`. Commit `6ada035` contains the Web Audio demo and its JavaScript. Commit `2ac56c3` removed them. Decide whether to restore the demo or retire the link before featuring this page.

## Making changes

- For a project entry, start in `projects.html`. Explain what the work is, when it happened, what Kurt contributed and who else was involved. Add a relevant image, recording or link when available. Confirm details and credits with Kurt or published material before turning the notes into copy.
- For a longer project, a separate page such as `projects/example/index.html` fits the existing link structure. Link to it from Projects and back using `../../projects.html`. Match filename capitalisation exactly.
- Every page has its own `<style>` block. The current design uses white sans-serif text on black, cyan links and 2rem padding. Link underlines vary by page. For a site-wide redesign, move common rules into a shared stylesheet and check each page for local overrides.
- Keep existing public URLs working. The root `CNAME` file specifies `kurtmiko.com`. Leave it intact during content and design work. The Git remote points to `haku5hu/kurtmiko` on GitHub. Verify hosting settings before assuming which branch publishes the site.

## Preview and check

From the repository root, run the following with Python 3 installed.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local home page](http://127.0.0.1:8000/) and refresh after edits. Stop the server with Ctrl+C.

There is no automated test suite. Follow each changed link in both directions, open the CV, and visit unlisted pages directly if edited. Check the browser tab title, heading, keyboard focus and readability on a phone and a desktop. The current pages lack a mobile viewport declaration, so check for text that appears zoomed out on phones.

Before committing, review `git diff` and `git status --short`. Include any new assets the pages need. Leave unrelated changes to the tracked macOS `.DS_Store` file out of the commit.
