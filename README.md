# Canera

**A static website for a study-abroad counselling concept.**

The site presents an introduction to Canera, counselling services, article previews, and booking links. It is built with HTML and CSS and contains no application server or package build.

## Preview locally

From the repository root, with Python 3 installed:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000).

## Pages and assets

| Path | Purpose |
| --- | --- |
| [`index.html`](index.html) | Landing page, about section, and service overview |
| [`services.html`](services.html) | Counselling service descriptions |
| [`book.html`](book.html) | Session options and external booking forms |
| [`blogs.html`](blogs.html) | Article previews |
| [`sttyles3.css`](sttyles3.css), [`services.css`](services.css), [`book.css`](book.css) | Page styles |

The booking page opens externally hosted forms. The article page currently references a missing `styles.css`, and some secondary-page navigation points to a missing `index2.html`. These are existing site-completeness issues to resolve before presenting the site as a finished portfolio piece.

## Hosting

The repository name follows GitHub Pages' user-site convention. To publish the static files, configure Pages to serve the repository root from the intended branch. Local preview does not verify the current Pages deployment or the operation of external booking forms.
