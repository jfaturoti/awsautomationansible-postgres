# Changes in this revision

Found with `ansible-lint` and `ansible-playbook --syntax-check` against `amazon.aws` 12.1:
- `rds_instance` does not accept `wait_timeout` (create and teardown) or `delete_automated_backups`
  (teardown). Both would have failed the first real run. Removed them; `wait: true` still waits
  for the instance.
- The password prompt referenced `db_master_username`, which is not loaded when prompts run.
  The prompt text no longer uses a variable.

Also:
- Turned on storage encryption for the instance (`storage_encrypted: true`).
- README notes now state what has been checked and what has not.
