
![Continuous Integration](https://github.com/floriandejonckheere/portfolio/workflows/Continuous%20Integration/badge.svg)
![Deployment](https://img.shields.io/github/deployments/floriandejonckheere/portfolio/github-pages?label=Deployment)

# README

This is the source code to [portfolio](https://florian.dejonckhee.re/).

## Setup

Install RVM and Ruby first

```
$ gem install bundler --no-ri --no-rdoc
$ bundle install
```

## Setup

```
$ rvm install `cat .ruby-version`
$ rvm gemset create `cat .ruby-gemset`
$ rvm use .
$ gem install bundler
$ bundle install
```

## Developing

```
$ middleman server
```

## Building

```
$ middleman build
```

## Static files

Place PDFs and other static files in `source/files/`. Middleman includes them in
the build automatically, and GitHub Pages serves them at `/files/<filename>`
(for example, `source/files/document.pdf` becomes `/files/document.pdf`).

These files are public, even if they are not linked from the website. Do not put
confidential files here.

## Deployment

GitHub Actions automatically builds the website and deploys it to GitHub Pages on every push to `master`.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.
