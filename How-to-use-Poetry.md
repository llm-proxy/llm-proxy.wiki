# Poetry
Our codebase will be using poetry to manage dependencies. You may be asking:

Why poetry?
- Handles venv
- Handles add/removing dependencies
- Easy to configure and use overall
- You can use poetry to publish to pypi
- Performance (uses lock file for speed)

## Migration steps
1. Remove venv and egg file
2. Install poetry using pip
```
pip install poetry
```
3. (Recommended) Change path of the .venv (virtual environment)
```
poetry config virtualenvs.in-project true
```
4. Create .venv
```
poetry install
```
5. Run .venv
```
poetry shell
```
6. (Optional) Adding/Removing new packages
```
poetry add <packagename>
poetry add -D <packagename> # For dev dependencies
poetry remove <packagename>
```
7. Deactivating venv
```
deactivate
```


References:
- https://www.youtube.com/watch?v=0f3moPe_bhk
- https://python-poetry.org/docs/
