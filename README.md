andrewrothstein.go_dev
=========
![Build Status](https://github.com/andrewrothstein/ansible-go_dev/actions/workflows/build.yml/badge.svg)

Set yourself up for go development with GOPATH set to ~/go.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.go_dev
  src: https://github.com/andrewrothstein/ansible-go_dev.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-go_dev/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.go_dev
```

Either way, the roles this one depends on are installed from git at the commits pinned in [meta/requirements.yml](meta/requirements.yml).

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - role: andrewrothstein.go_dev
      go_dev_install:
        - pkg: github.com/cloudflare/cfssl/cmd/...
          target: cfssl
```

See [test.yml](test.yml)

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
