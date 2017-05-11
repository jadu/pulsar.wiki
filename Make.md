The `make` command installs the local dependencies required to set up a Pulsar development environment. [Check the file](https://github.com/jadu/pulsar/blob/develop/makefile) to see what it installs.

## Known working versions of dependencies

Constitutes a 'works on my machine' baseline.

| Dependency  | Version |
| ----------- | ------- |
| Node        | 6.9.2   |
| NPM         | 4.4.4   |
| ImageMagick | 6.9.5-9 |
| PhantomJS   | 2.1.1   |
| Ruby        | 2.3.0p0 |

## Vagrant related issues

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