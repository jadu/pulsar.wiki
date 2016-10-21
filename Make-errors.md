# Known working versions of dependencies

| Dependency | Version |
| ---------- | ------- |
| Node       | v5.8.0  |
| Node       | v5.8.0  |
| Node       | v5.8.0  |
| Node       | v5.8.0  |
| Node       | v5.8.0  |

# Vagrant related issues

When attempting to `vagrant up`, the following error is observed.

```
An unexpected error occurred while loading the Vagrant VMware
provider. Please contact support with the following
error code: '7'.
Vagrant failed to initialize at a very early stage:

The plugins failed to load properly. The error message given is
shown below.

exit
```

Solution

```
rm -rf ~/.vagrant.d/plugins.json
```

Vagrant commands should now run as normal.