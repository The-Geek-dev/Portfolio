# Contributing

Thanks for taking the time to help improve this portfolio page.

## Reporting a problem or idea

Open an issue using the **Bug report** or **Feature request** template. For visual problems, include your browser, device and a screenshot.

## Making a change

1. Fork the repository and create a branch:
   ```bash
   git checkout -b fix/short-description
   ```
2. Edit `index.html`. Everything (markup, styles and scripts) lives in that one file.
3. Check your change locally:
   ```bash
   python3 -m http.server 8000
   ```
   then open `http://localhost:8000` on a desktop width and on a phone width (below 820px).
4. Commit with a clear message, push your branch, and open a pull request using the template.

## Guidelines

- Keep it dependency-free: no frameworks, bundlers or build steps.
- Keep the page fast: compress any images you add.
- Keep personal content (my details, projects, experience) as it is unless you're fixing a typo; for your own portfolio, fork the repo and make it yours.

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
