# CLAUDE.md

Deletes every AWS Glacier archive and vault in an account. `main.py` lists vaults, runs an inventory-retrieval job per vault, deletes each archive, then deletes the vault. No confirmation prompt.

## Never run main.py

It irreversibly deletes all Glacier data in whatever account the ambient AWS credentials point to. To check a change, run the tests.

## Commands

No dependency manifest exists; dependencies are `boto3` (pulls in `botocore`).

```bash
uv run --no-project --with boto3 --with pytest python -m pytest tests -q
```

`tests/` has no `__init__.py`, so `python -m unittest discover` fails; use pytest. Some tests leave boto3 credential lookup unmocked, so in the sandbox they stall on the EC2 metadata endpoint (169.254.169.254) before passing.

## Architecture

- `app/credential_manager.py`: `CredentialManager` fetches STS session tokens and builds Glacier clients, refreshing when within 5 minutes of expiry. Every `app/` function creates its own instance.
- `app/list_archives.py`: starts an inventory job and polls `describe_job` every 900s. Inventory jobs take hours, so a full run does too.
- `app/list_vaults.py`, `delete_archives.py`, `delete_vault.py`: thin wrappers that log and swallow errors.

## Known defects

- `delete_vault` and `delete_archive` return `None` (annotated `NoReturn`), but `main.py` tests `delete_vault`'s result, so it always reports failure.
- `list_vaults` returns an error string on failure, which `main()` iterates character by character.
- README install and run instructions name files that do not exist (`requirements.txt`, `glacier_vault_cleaner.py`).

## Issue tracker

GitHub Issues in `ckrough/aws-glacier-cleaner`.
