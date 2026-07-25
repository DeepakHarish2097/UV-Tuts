# UV Python

## Create a new project

```bash
uv init new_app
```

This will create the project with these files

```bash
new_app/
├── .gitignore
├── .python-version
├── main.py
├── pyproject.toml
└── README.md
```

### UV initialise for existing project

```bash
uv init
```

### Install packages from existing `requirements.txt`

```bash
uv add -r requirements.txt
```

### Sync Files

```bash
uv sync
```

With the existing `uv.lock` file and the entire project folder we can install the packages in a new machine which will create a new virtual environment `.venv`.

## Install Packages

```bash
cd new_app
uv add flask requests
```

This will create a virtual environment `.venv` and a file `uv.lock` which consists of all the dependency packages and also update the `pyproject.toml` file.

- [**`pyproject.toml`**](new_app/pyproject.toml)

- [**`uv.lock`**](new_app/uv.lock)

### Tree view of the packages

```bash
uv tree
```

```bash
Resolved 14 packages in 2ms
new-app v0.1.0
├── flask v3.1.3
│   ├── blinker v1.9.0
│   ├── click v8.4.2
│   │   └── colorama v0.4.6
│   ├── itsdangerous v2.2.0
│   ├── jinja2 v3.1.6
│   │   └── markupsafe v3.0.3
│   ├── markupsafe v3.0.3
│   └── werkzeug v3.1.8
│       └── markupsafe v3.0.3
└── requests v2.34.2
    ├── certifi v2026.7.22
    ├── charset-normalizer v3.4.9
    ├── idna v3.18
    └── urllib3 v2.7.0
```

## Run the project using uv

```bash
uv run main.py
```

## Uninstall a package

```bash
uv remove flask
```

## To install a tool

```bash
uv tool install ruff
```

## To uninstall a tool

```bash
uv tool uninstall ruff
```

## List tool

```bash
uv tool list
```

## Upgrade tool

```bash
uv tool upgrade ruff
```

### Upgrade all

```bash
uv tool upgrade --all
```
