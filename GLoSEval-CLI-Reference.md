# GLoSEval CLI Reference

(documenting features added for [SOC-285](https://synereo.atlassian.net/browse/SOC-285))

```
$ sbt "gloseval/run --help"
...
[info] Running com.biosimilarity.evaluator.spray.Boot --help
[info] GLoSEval Alpha
[info] Usage: GLoSEval [start|import|reset] [options]
[info] 
[info]   --help                   prints this usage text
[info] 
[info] Command: start
[info]   Start GLoSEval
[info] 
[info] Command: import [options]
[info]   Reset the Database, Start GLoSEval, and run the Importer
[info]   -f, --file <file>        file to import.
[info] 
[info]   If no file is specified, the importer will import the file specified
[info]   in the 'ImporterServiceDemoDataFile' field of eval.conf.
[info] 
[info] Command: reset
[info]   Reset the Database
[success] Total time: 2 s, completed Aug 22, 2016 3:27:29 PM
```


## Starting/Stopping the GLoSEVal server

There are two ways to start the GLoSEval server:

```
$ sbt gloseval/run
```

or

```
$ sbt "gloseval/run start"
```

To stop the running server, press CTRL-C.

## Running the Importer

To reset the database, start the GLoSEval server, and run the Importer with the data file specified in the `ImporterServiceDemoDataFile` field of `eval.conf`:
```
sbt "gloseval/run import"
```

To reset the database, start the GLoSEval server, and run the Importer with a specific data file
```
sbt "gloseval/run import -f <path/to/other/file.json>"
```
or
```
sbt "gloseval/run import --file <path/to/other/file.json>"
```

After the Importer finishes, the server will be left running for continued testing.

## Resetting the Database:

To reset MongoDB:
```
sbt "gloseval/run reset"
```

## NOTES:

* All of the commands listed above can be run from the sbt console by omitting both the `sbt` portion of the invocation and the quotes surrounding the specific command.
