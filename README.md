# Research Computing Accounting Portal

University of Bath · Research Computing Team (DDaT)

User documentation for the Research Computing Account Management (RCAM) portal.

- [Access RCAM](https://rcam.bath.ac.uk)
- [Documentation](https://research-software-skills-bath.github.io/intro-portal/)

## Build locally

The existing GitHub Actions workflow uses Python 3.11 and NBFancy. From the repository root:

```bash
python -m pip install "jinja2==3.0.3" nbfancy
nbfancy configure -y all_magic
nbfancy render
nbfancy html
```

Source notebooks are in `nbplain/`; shared header and footer are in `config/`. The workflow publishes `html/` to `gh-pages` on pushes to `main`.
