- **What this directory holds:** one runnable playbook per module. Each one runs on localhost
  against a database named `secrets.kdbx`, created beside the playbooks.
- **How to run one:** install the collection, then run the playbook with `ansible-playbook`.

```bash
ansible-galaxy collection install hasnimehdi91.keepass
ansible-playbook create_database.yml
```

## Playbooks

Run them in this order to follow a secret from its creation to its removal:

```mermaid
flowchart LR
    create["create_database.yml"] --> write["secret_writer.yml"]
    write --> read["secret_reader.yml"]
    read --> group["group_reader.yml"]
    group --> remove["secret_remover.yml"]

    classDef step fill:#4477DD22,stroke:#4477DD
    class create,write,read,group,remove step
```

| Playbook | What it does | Module page |
| --- | --- | --- |
| [create_database.yml](https://github.com/Black-Cockpit/keepass/blob/master/docs/examples/create_database.yml) | Creates `secrets.kdbx`. | [create_database](https://github.com/Black-Cockpit/keepass/wiki/create_database) |
| [secret_writer.yml](https://github.com/Black-Cockpit/keepass/blob/master/docs/examples/secret_writer.yml) | Writes the secret `foo/bar/secret`. | [secret_writer](https://github.com/Black-Cockpit/keepass/wiki/secret_writer) |
| [secret_reader.yml](https://github.com/Black-Cockpit/keepass/blob/master/docs/examples/secret_reader.yml) | Reads the secret `foo/bar/secret`. | [secret_reader](https://github.com/Black-Cockpit/keepass/wiki/secret_reader) |
| [group_reader.yml](https://github.com/Black-Cockpit/keepass/blob/master/docs/examples/group_reader.yml) | Reads the secrets of the group `foo/bar`. | [group_reader](https://github.com/Black-Cockpit/keepass/wiki/group_reader) |
| [secret_remover.yml](https://github.com/Black-Cockpit/keepass/blob/master/docs/examples/secret_remover.yml) | Removes the secret, then the group `foo` and its content. | [secret_remover](https://github.com/Black-Cockpit/keepass/wiki/secret_remover) |

The password in these playbooks is a placeholder. In a real playbook, take `db_password` from
Ansible Vault or from a prompt, never from a file committed in clear text.
