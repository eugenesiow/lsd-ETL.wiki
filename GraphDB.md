## GraphDB (OWLIM)

### SRBench

1. `git clone https://github.com/eugenesiow/lsd-ETL.git`
2. You need to have [maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) installed.
3. `cd lsd-ETL`
4. `mvn dependency:copy-dependencies package`
5. `cd target`
6. Download and extract a version of [GraphDB](http://graphdb.ontotext.com/) from ontotext. We will be using the loadRDF class.
7. `java -cp ETL-0.1.0.jar CreateOwlimSettings folderPath exampleTTL outputPath scriptPath rdfPath start end`
  * `folderPath` directory with stations RDF to load
  * `exampleTTL` the ttl file with a sample settings file to reference. `StationName` strings will be replaced with the actual station name
  * `outputPath` the output directory for all the generated station settings ttl files
  * `scriptPath` the file path to the script thats generated
  * `rdfPath` same as the folderPath
  * `start` the station number to start generating from (this is due to the large overall size of repositories so they might have to be generated in batches)
  * `end` the station number to end generating, the station numbers are just the alphabetical order of reading the RDF files in the folderPath directory.
8. Run the output script you specified at scriptPath. This generates the GraphDB repositories for each station.
9. `java -cp ETL-0.1.0.jar CreateOwlimQueries folderPath outputPath stationPath`
  * `folderPath` directory with SPARQL queries
  * `outputPath` directory to output SPARQL queries in a URL encoded format so they can be sent as CURL requests
  * `stationPath` directory with stations RDF to load
10. Start the GraphDB instance on your remote server.
11. Put the generated repositories together with your remote server (on the same machine) and ensure the directory is accessible by the server.
12. Run from outputPath the `queryNow.sh` script which will issue CURL queries to the remote repository. It adds a repository (station) and runs queries 1 through 10, then deletes the repository after recording query times. This uses the GraphDB workbench RESTful server. This process has to be done because memory is limited and not all the stations (repositories) can be loaded in-memory at any one time.
13. Results are appended to the `results_q1.out` file for q1 and so on.