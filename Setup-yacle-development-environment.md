

# How to execute test no 1

require
* cwltest
* yacle



```
cd cwl
./run_test.sh RUNNER=yacle -n1
```

## cwltest install using pip install --user

Almost case it is success

```
pip install cwltest
```

Sometimes error happens old Mac environment

```
pip install cwltest --no-dependencies --user
pip install junit_xml --user
pip install ruamel.yaml --user
```

```
pip install schema_salad --user
```

# How to see coverage of conformance test

```
go install . ;  cwl/run_test.sh RUNNER=yacle &> out
grep "^Test" out | less
```