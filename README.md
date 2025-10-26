# Step Sequencers

## Directories

__fEducation__ is based on [Step By Step](https://cycling74.com/books/step-by-step) 
by Gregory Taylor.  The [book patches are here](https://s3.amazonaws.com/cycling74-books/StepbyStep_Patches.zip).

It includes Python scripts and Max Msp patches.

__fExperiments__ contains files used to develop new ideas.

__fToBuild__ contains files describing new ideas implemented in Python and Max Msp.

---

## Project creation and use

To install uv

```zsh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

To upgrade uv

```zsh
uv self update
```

To install ruff (globally)

```zsh
uv tool install ruff@latest
```

To upgrade ruff

```zsh
uv tool upgrade ruff
```

To install ty (globally)

```zsh
uv tool install ty@latest
```

To upgrade ty

```zsh
uv tool upgrade ty
```

---

Install the latest python, in this case 3.15.

```zsh
uv python install 3.15 --default
```

Then update this line in ```pyproject.toml```.

```zsh
requires-python = ">=3.15"
```

Create the project and open its README.

```zsh
uv init ano-step
cd ano-step
subl README.md
```

To run main.py, do this:

```zsh
uv run main.py
```
