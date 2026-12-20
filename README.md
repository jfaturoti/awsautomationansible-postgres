# AWS automation with Ansible: PostgreSQL on RDS

Creates the `awspgdb` lab instance from the `postgres-on-rds` lab in one run, and tears it down afterwards. It does the same steps as the console walkthrough, with the security group limited to your current IP.

## Prerequisites

- Python 3.9+ and `pip install ansible-core` (or install `ansible`).
- The AWS collection: `ansible-galaxy collection install -r requirements.yml`.
- AWS credentials in your environment (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, or a profile via `AWS_PROFILE`). Use a least-privilege IAM user, not root.
- The VPC id that hosts the instance (see `group_vars/all.yml`).

## Create

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook create.yml -e vpc_id=vpc-xxxxxxxx
```

You are prompted for the master password, twice. It is never written to a file. The security group opens 5432 only to the IP the playbook detects.

## Check and connect

Copy the endpoint from the output into `.env` in the `postgres-on-rds` repo, then:

```bash
./scripts/check_connection.sh
./scripts/connect.sh
```

## Tear down

```bash
ansible-playbook teardown.yml -e confirm_delete=awspgdb
```

The playbook refuses to run unless `confirm_delete` matches the identifier. It deletes the instance without a final snapshot, so do not use it on data you need.

## Notes

- The free tier depends on your AWS account and its credit plan. The playbook sets a free-tier instance class, but AWS decides what is free.
- Storage is set to 20 GB. Change `db_allocated_storage_gb` if you need more.
- To connect from outside the VPC, `publicly_accessible` must be `true`. For production, keep it `false` and use a private network.
- The playbooks pass `ansible-playbook --syntax-check` and `ansible-lint` with `amazon.aws` 12.1. They have not yet been run against a live AWS account.
- Automated backups are removed with the instance only if the account's RDS settings say so. Check **Automated backups** in the RDS console after teardown.

## Files

```
create.yml          creates the security group and the RDS instance
teardown.yml        deletes the instance and the security group, with confirmation
group_vars/all.yml  region, identifier, instance class, storage, VPC
requirements.yml    amazon.aws collection
ansible.cfg         localhost inventory
```
