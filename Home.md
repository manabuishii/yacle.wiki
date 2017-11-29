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
|15|null-expression1-tool.cwl|null-expression1-job.json|NG|valid|
|16|null-expression1-tool.cwl|null-expression2-job.json|NG|valid|
|17|null-expression2-tool.cwl|null-expression2-job.json|NG|valid|
|18|wc-tool.cwl|wc-job.json|NG|valid|
|19|parseInt-tool.cwl|parseInt-job.json|NG|valid|
|20|wc2-tool.cwl|wc-job.json|NG|valid|
|21|count-lines1-wf.cwl|wc-job.json|NG|valid|
|22|count-lines2-wf.cwl|wc-job.json|NG|NG|
|23|count-lines3-wf.cwl|count-lines3-job.jso|NG|valid|
|24|count-lines4-wf.cwl|count-lines4-job.json|NG|valid|
|25|count-lines6-wf.cwl|count-lines6-job.json|NG|valid|
|26|count-lines7-wf.cwl|count-lines6-job.json|NG|valid|
|27|count-lines5-wf.cwl|empty.json|NG|valid|
|28|count-lines5-wf.cwl|wc-job.json|NG|valid|
|29|env-tool1.cwl|env-job.json|NG|valid|
|30|scatter-wf1.cwl|scatter-job1.json|NG|NG|
|31|scatter-wf2.cwl|scatter-job2.json|NG|valid|
|32|scatter-wf3.cwl|scatter-job2.json|NG|valid|
|33|scatter-wf4.cwl|scatter-job2.json|NG|valid|
|34|scatter-wf1.cwl|scatter-empty-job1.json|NG|NG|
|35|scatter-wf2.cwl|scatter-empty-job2.jso|NG|valid|
|36|scatter-wf3.cwl|scatter-empty-job3.json|NG|valid|
|37|scatter-wf3.cwl|scatter-empty-job2.json|NG|valid|
|38|scatter-wf4.cwl|scatter-empty-job4.json|NG|valid|
|39|echo-tool.cwl|env-job.json|NG|valid|
|40|count-lines8-wf.cwl|wc-job.json|NG|valid|
|41|env-wf1.cwl|env-job.json|NG|valid|
|42|env-wf2.cwl|env-job.json|NG|valid|
|43|env-wf3.cwl|env-job.json|NG|valid|
|44|count-lines9-wf.cwl|empty.json|NG|valid|
|45|count-lines11-wf.cwl|empty.json|NG|valid|
|46|count-lines11-wf.cwl|file1-null.json|NG|valid|
|47|count-lines11-wf.cwl|cat-job.json|NG|valid|
|48|revsort.cwl|revsort-job.json|NG|valid|
|49|cat5-tool.cwl|cat-job.json|NG|valid(ただしundefinedがあるよといわれる)|
|50|search.cwl|search-job.json|NG|valid|
|51|rename.cwl|rename-job.json|NG|valid|
|52|wc4-tool.cwl|wc-job.json|NG|valid|
|53|schemadef-tool.cwl|schemadef-job.json|NG|valid|
|54|schemadef-wf.cwl|schemadef-job.json|NG|valid|
|55|params.cwl|empty.json|NG|valid|
|56|params2.cwl|empty.json|NG|valid|
|57|metadata.cwl|cat-job.json|NG|valid|
|58|formattest.cwl|formattest-job.json|NG|valid|
|59|formattest2.cwl|formattest2-job.json|NG|valid|
|60|formattest3.cwl|formattest2-job.json|NG|valid|
|61|optional-output.cwl|cat-job.json|NG|valid|
|62|step-valuefrom-wf.cwl|step-valuefrom-wf.json|NG|valid|
|63|step-valuefrom2-wf.cwl|step-valuefrom-job.json|NG|valid|
|64|step-valuefrom3-wf.cwl|step-valuefrom-job.json|NG|valid|
|65|record-output.cwl|record-output-job.json|NG|valid|
|66|test-cwl-out.cwl|empty.json|NG|valid|
|67|test-cwl-out2.cwl|empty.json|NG|valid|
|68|glob-expr-list.cwl|abc.json|NG|valid|
|69|scatter-valuefrom-wf1.cwl|scatter-valuefrom-job1.json|NG|NG|
