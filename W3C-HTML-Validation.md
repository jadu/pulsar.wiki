## How to use

In order to improve the quality of the HTML code of Pulsar, a W3C Standards HTML Validator has been integrated into Grunt as a task ([W3C HTML Validation](https://www.npmjs.com/package/grunt-w3c-html-validation)). With vagrant up, type in terminal '**grunt validate**' to produce a report for the HTML. It is especially useful when a new component is integrated in lexicon.

## Further information about how the validator works

To accomplish this task [CasperJS](http://casperjs.org/) was used. Because the pages in lexicon have php or html.twig extensions there was a need to capture their pure HTML structure. Casper does this, after we provide it with a sophisticated filtered list of links that are mapped from the primary menu links. The generated HTML files are HTML linted and a new report is generated about possible errors in the test/validation/error_reports.