# Installing the Source Base

```sh
python3 -m venv .env
source ./.env/bin/activate
pip install .
```

This loads the required dependencies and the codebase into a local Python environment.

To run an example test:

```sh
python3 -m RSTemulator -v -asm testfiles/main.s --test-file testcases/example.py
```
