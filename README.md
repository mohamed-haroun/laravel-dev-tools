# Laravel Dev Tools

Four free tools for Laravel developers, by [Mohamed Haroun](https://mohamedharoun.site). They run entirely in your browser: nothing you paste is uploaded to a server or stored.

**Live: [English](https://mohamed-haroun.github.io/laravel-dev-tools/en/) · [العربية](https://mohamed-haroun.github.io/laravel-dev-tools/)**

## The tools

### [N+1 detector + Eloquent query explainer](https://mohamed-haroun.github.io/laravel-dev-tools/en/n-plus-one-detector/)
Paste a query log or a loop that queries inside a loop. It shows where the N+1 is and what the eager-loading fix looks like. A second tab takes any Eloquent line and shows the SQL it runs and the indexes it would want.

### [Migration diagram + MySQL converter](https://mohamed-haroun.github.io/laravel-dev-tools/en/migration-diagram/)
Paste migration files and get an ER diagram with Mermaid export and schema warnings. Or go the other way: paste a MySQL dump and get migrations to start from.

### [Laravel 13 upgrade checker](https://mohamed-haroun.github.io/laravel-dev-tools/en/laravel-upgrade-checker/)
Paste your `composer.json` and see what could block an upgrade to Laravel 13: the PHP constraint, the framework version, and packages pinned to fixed versions.

### [Package health checker](https://mohamed-haroun.github.io/laravel-dev-tools/en/package-health/)
Before adding a dependency: latest version, last release date, download count and whether the package is abandoned. The data is read live from Packagist when you check.

## What these are not

These are heuristics, not a code review. They point at where to look; they do not replace reading your code, your query log or the Laravel docs. The upgrade checker reads `composer.json` only, so it does not resolve the dependency tree, and package health is only as current as Packagist.

## Run it locally

No build step and no dependencies. Clone the repo and open `en/index.html`, or serve the folder:

```bash
git clone https://github.com/mohamed-haroun/laravel-dev-tools.git
cd laravel-dev-tools
python3 -m http.server 8000   # then open http://localhost:8000/en/
```

The Arabic pages are the same tools in the root of the repo; the English ones are under `en/`.

## Built by

Mohamed Haroun, Laravel backend developer in Cairo.
[GitHub](https://github.com/mohamed-haroun) · [LinkedIn](https://www.linkedin.com/in/mohamed-haroun-673b67122) · [YouTube (Haroun Dev)](https://www.youtube.com/@haroundev) · [mohamedharoun.site](https://mohamedharoun.site)
