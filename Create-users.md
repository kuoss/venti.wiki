This guide outlines the steps to create a new user and securely store their password hash in your application's configuration.

1. Generating a Password Hash
* **Install the `htpasswd` tool**: If you haven't already, install the `htpasswd` tool using your package manager. For Debian-based systems (like Ubuntu), you can use:

```console
$ sudo apt-get install apache2-utils
```

* **Generate the hash**: Use the htpasswd command to generate a secure hash for your new user's password. Replace `testuser` with the desired username and `topsecret` with the user's password.

```console
$ htpasswd -nbBC 12 testuser topsecret
testuser:$2y$12$LbMigrXXYhtJcQ0kwI5Wue1uYzF20idYdWECtl3P79Ack.GhwnDOO
```

Next, update the /app/etc/users.yml file with the new user's information:

2. **Updating the `users.yml` Configuration File**

* **Locate the file**: Open the `users.yml` file located at `/app/etc/users.yml`.
* **Add the user**: Add a new entry for your user, including their username and the generated hash.

```yaml
users:
# ... other users go here
- username: testuser
  hash: $2y$12$LbMigrXXYhtJcQ0kwI5Wue1uYzF20idYdWECtl3P79Ack.GhwnDOO
  isAdmin: false
```

* if you are using the [`venti-stack`](https://artifacthub.io/packages/helm/kuoss/venti-stack) chart, you can set it in `values.yaml` as follows.
```yaml
venti:
  config:
    users:
    # ... other users go here
    - username: testuser
      hash: $2y$12$LbMigrXXYhtJcQ0kwI5Wue1uYzF20idYdWECtl3P79Ack.GhwnDOO
      isAdmin: false
```

> [!NOTE]  
> * **Security**: Never store passwords in plain text. Always use a secure hashing algorithm like bcrypt (as used by `htpasswd`) to protect user credentials.
> * **Password Complexity**: Encourage users to choose strong passwords that include a mix of uppercase and lowercase letters, numbers, and symbols.
