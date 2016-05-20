## TDB

### SRBench

1. `git clone https://github.com/eugenesiow/lsd-ETL.git`
2. You need to have [maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) installed.
3. `cd lsd-ETL`
4. `mvn dependency:copy-dependencies package`
5. `cd target`
6. `java -cp ETL-0.1.0.jar TestTDBQuery folderPath queryPath outputPath queryName runs jdbcConnection`
  * `folderPath` is the path with the mappings of all stations in `.nt` format
  * `queryPath` is the path with the queries in `.sparql` format
  * `outputPath` is the path that the results will be outputted to as `results_tdb_$queryName_run$runNumber.csv` files
  * `queryName` is the name of the query e.g. `q1` will then read a `$queryPath/q1.sparql` query
  * `runs` is the number of runs.
  * `jdbcConnection` is the remote or local jdbc connection string e.g. `jdbc:jena:remote:query=http://192.168.0.103:8080/`

If you've created the TDB databases and need a simple server to serve them on-demand from a folder, try the [tdb-jetty]() server we've built for this.