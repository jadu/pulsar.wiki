Add this as a comment on pull requests as a quick sanity check.

```
# Breaking change quick checklist

**This is not an exhaustive list of what constitutes a breaking change**

| Does this pull request... | Yes / No |
| ---- | ---- |
| require changes to `main.js` |  |
| require changes to `index.js` |  |
| require changes to `pulsar.scss` |  |
| require changes to `gruntfile.js` |  |
| require changes to `package.json` (not including dev dependencies) |  |
| require changes to `base.html.twig` (or other core views like header/footer) |  |
| require new arguments to be passed to a js component |  |
| require markup changes to maintain functionality |  |
```