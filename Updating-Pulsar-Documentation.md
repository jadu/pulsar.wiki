# Initial installation

Pulsar has a `gh-pages` grunt task to assist with publishing, and will then need Jekyll and the required gems installing from the docs directory, so...

```
cd ~/path/to/pulsar/
npm install
cd docs/
bundle install
```

# Run local Jekyll server with

```
bundle exec jekyll serve --config _config.yml,_config-local.yml
```

This will start serving the docs at [http://127.0.0.1:4000/](http://127.0.0.1:4000/), any edits you make to the files should automatically be available to the browser after a refresh.

Adding new categories will require the server to be restarted, documentation for that to follow.

# Pushing changes to GitHub pages

Because of the way we swap local config files, this works better if you just stop the local server before running this command, and starting it again afterwards.

```
jekyll build && grunt gh-pages
```

This will ask you for your GitHub credentials, you will need write access to the Pulsar repository to be able to publish to the `gh-pages` branch. 

Once this is done you can restart your local server.
