# PixelVault — PRG 230 Week 8

Capture. Organize. Deliver.

Website: https://yuneshbyte01.github.io/web-programming/

## Run

Open `index.html` directly, or use VS Code Live Server. No build step, npm, server, login, API or database. Bootstrap 5.3.6 CSS and official bundle are included locally; Bootstrap Icons 1.11.3 loads from jsDelivr (internet needed for icons).

## Replace image placeholders

All 20 bundled JPEGs are deliberately labeled placeholders: direct Pexels downloads were blocked when packaging. On Windows, open PowerShell in this directory and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\Download_PixelVault_Images.ps1
```

The script replaces a placeholder only after a JPEG-signature check; it is not network-tested. Source links and license are in `docs/IMAGE-SOURCES.md`. Confirm permissions and content before publishing.

## Existing repository

Switch to your existing `week-8` branch (`git switch week-8`), or create it with `git switch -c week-8` if it does not yet exist. Extract the ZIP into a temporary folder and copy the contents into the repository root. Back up existing files before replacing conflicting names; do not delete `.git`. Then review `git status`, commit and push.

## Scope

Static public pages, studio dashboard, five projects with two galleries each, client collections, image preview modals, downloadable sample images, tables and registration/contact forms. All data is hardcoded directly in HTML. Forms use browser validation and navigate to a static confirmation; no inputs have names, so form values are not sent. Create/edit/settings actions are non-persistent demos. No custom CSS or JavaScript; official Bootstrap CSS/JS and Bootstrap Icons only. All records are fictional.

## Academic note

Week 8 calls for a presentation of work from Weeks 1–7. This website is a demonstration artifact, not the required slide presentation. The photography platform is a scope choice and does not implement the earlier online-shopping requirement literally.

## Design

See `docs/PixelVault_Visual_Style_Guidelines.pdf` and `docs/PixelVault_Design_System.json`. The JSON is documentation only, not consumed by the site.

## Third-party assets

Bootstrap 5.3.6 (MIT), Bootstrap Icons 1.11.3 (MIT), and selected Pexels photo source references (Pexels license). The local Bootstrap files retain their original license notices.
