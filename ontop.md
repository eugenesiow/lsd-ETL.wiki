## ontop

### SRBench

1. `git clone https://github.com/eugenesiow/lsd-ETL.git`
2. You need to have [maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) installed.
3. `cd lsd-ETL`
4. `mvn dependency:copy-dependencies package`
5. `cd target`
6. `java -cp ETL-0.1.0.jar CreateOntopQueries stationPath mappingFolder outputPath`
  * `stationPath` is the path with the RDF of stations to get a listing of stations
  * `mappingFolder` is the R2RML folder for all stations
  * `outputPath` is the path for the logged output from ontop
7. Start the H2 server.
8. In the outputPath run `./query_ontop.sh`

### Processing SRBench ontop logs

1. `java -cp ETL-0.1.0.jar ProcessOntopLog folderPath outputPath`
  * `folderPath` is the directory with the ontop output logs
  * `outputPath` is the output directory for the processed results of each query as a `q$i.csv` file where $i is a number from 1 to 10
2. Output format of the processed logs is `stationName,startTransTime,endTransTime,endExecutionTime,transTime,executionTime,totalTime`.