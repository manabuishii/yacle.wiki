Welcome to the yacle wiki!

Test status of cwltest run with yacle.
And schema_salad_tool check.

|No|tool(.cwl)|job(.json)|CWL Test|schema_salad_tool|
| :-: | :-: | :-: | :-: | :-: |
|1|bwa-mem-tool.cwl|bwa-mem-job.json|OK|valid|
|2|binding-test.cwl|bwa-mem-job.json|OK|valid|
|3|tmap-tool.cwl|tmap-job.json|NG|valid|
|4|cat1-testcli.cwl|cat-job.json|NG|valid|
|5|cat1-testcli.cwl|cat-n-job.json|OK|valid|
|6|template-tool.cwl|cat-job.json|NG|valid|
|7|cat3-tool.cwl|cat-job.json|NG|valid|
|8|cat3-tool-shortcut.cwl|cat-job.json|NG|valid|
|9|cat3-tool-mediumcut.cwl|cat-job.json|NG|valid|
|10|stderr.cwl|empty.json|NG|valid|
|11|stderr-shortcut.cwl|empty.json|NG|valid|
|12|stderr-mediumcut.cwl|empty.json|NG|valid|
|13|cat4-tool.cwl|cat-job.json|NG|valid|
|14|null-expression1-tool.cwl|empty.json|NG|valid|



