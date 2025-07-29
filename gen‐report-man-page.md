## Name
gen-report - generate a report from previous test campaign results

## Synopsis
```
python3 -m gen_report \
  --report_file path/to/previous/report_file.json \
  --folder /path/to/new/report/directory/ \
  --filename new_report_filename \
  --format { docx | pdf | xml | json | csv } \
  --detailed { false | true } \
```

## Description
The gen-report() command is used to generate a new report from previous test campaign results.  It can be used to create a new report with more or less detail or in a different format from the report previously generated when the test campaign was run.

## Command Summary

`--report_file path/to/previous/report_file.json`

Identifies the report from from a previous campaign to use as input to the new report.

`--folder /path/to/new/report/directory/`

Identifies the folder where the new report will be stored.

`--filename new_report_filename`

Identifies the filename of the new report (does not include the filename extension).

`--format { docx | pdf | xml | json | csv }`

Identifies the desired report format.
* PDF and DOCX: summary or detailed reports for humans
* XML(JUnitXML): for CI/CD integration
* JSON & CSV: for data analysis

`--detailed { false | true }`

Indicates whether a detailed report should be generated:
* false: include a verdict for each requirement tested. Default value.
* true: include a verdict for each requirement and each variation
