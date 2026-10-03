- **What this directory holds:** one page per module of the collection, with its options, its
  behaviour, what it returns, and examples.
- **How to call a module:** by its fully qualified name, `hasnimehdi91.keepass.<module>`.
- **What they share:** every module takes `db_path` and `db_password`, masks the password in
  its output, and supports check mode.

## Documentation Map

- [create_database](https://github.com/Black-Cockpit/keepass/wiki/create_database): creates a fresh, empty database.
- [secret_writer](https://github.com/Black-Cockpit/keepass/wiki/secret_writer): writes a secret, and creates the groups of its path.
- [secret_reader](https://github.com/Black-Cockpit/keepass/wiki/secret_reader): reads one secret.
- [group_reader](https://github.com/Black-Cockpit/keepass/wiki/group_reader): reads the secrets of one group.
- [secret_remover](https://github.com/Black-Cockpit/keepass/wiki/secret_remover): removes a secret or a group.

## Reading Path

- **First,** [Paths And Return Values](https://github.com/Black-Cockpit/keepass/wiki/Paths-And-Return-Values), which
  every module page relies on.
- **To store secrets,** [create_database](https://github.com/Black-Cockpit/keepass/wiki/create_database), then
  [secret_writer](https://github.com/Black-Cockpit/keepass/wiki/secret_writer).
- **To use secrets,** [secret_reader](https://github.com/Black-Cockpit/keepass/wiki/secret_reader) and [group_reader](https://github.com/Black-Cockpit/keepass/wiki/group_reader).
- **To clean up,** [secret_remover](https://github.com/Black-Cockpit/keepass/wiki/secret_remover).
