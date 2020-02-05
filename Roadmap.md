`cmdb` - portmanteau of the abbreviations for command (cmd) and database (db)

`cmdb` v0.1
- [ ] create `cmdb` server
  - [ ] create git project on `cmdb` server containing:
    - [ ] `config.yaml`
    ```text
    # using a local directory
    # data_directory: $HOME/.cmdb
    # using a remote directory to store `cmdb` info
    data_directory: $USER@cmdb:/srv

    # if using a remote directory for cmdb data, immediately pushes changes to remote
    # if set to `false` pushes can be made with `cmdb --push`
    push_on_change: true

    # if using a remote directory for cmdb data, immediately pushes changes to remote
    # if set to `false` pushes can be made with `cmdb --pull`
    pull_on_change: true
    ```
    - [ ] `$USER.cmdb` for each user (text file), e.g.
    ```text
    command: apt -y install
    user: root
    description: (optional)
    tags: ["packages", "debian"]

    command: dpkg -qa | grep '^yk'
    user: l0xy
    description: "checks to see if package is installed"
    tags: ["packages", "debian"] 
    ```
 
- [ ] create `cmdb` client