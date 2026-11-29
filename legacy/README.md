# Legacy winery site

This folder preserves the previous site, including its HTML, language script,
assets, compiled Tailwind CSS, package manifests, and Tailwind configuration.
The current site is the static page in the repository root.

Preview from the repository root with:

    python -m http.server 8766 --bind 127.0.0.1

Then open http://127.0.0.1:8766/legacy/.

To rebuild the old stylesheet, run these commands from this folder:

    npm ci
    npx tailwindcss -i ./input.css -o ./dist/output.css

The original external Vue and Flowbite dependencies are retained.
The domain configuration (CNAME) remains in the repository root for the current site.