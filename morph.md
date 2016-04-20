## morph

### SRBench

1. `git clone https://github.com/eugenesiow/lsd-ETL.git`
2. You need to have [maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) installed.
3. `cd lsd-ETL`
4. `mvn dependency:copy-dependencies package`
5. `cd target`
6. `java -cp ETL-0.1.0.jar CreateMorphQueries folderPath settingsPath outputPath stationPath logPath`
  * `folderPath` is the directory with the SRBench SPARQL queries
  * `settingsPath` is the path of a sample .r2rml.properties file
  * `outputPath` is the path to generate all the settings files
  * `stationPath` is the directory with all the station RDF files used to get a listing of all the stations
  * `logPath` is the output directory of the morph engines logged output
7. Start the H2 server.
8. In the outputPath run `./run_srbench.sh`

### Processing SRBench morph logs

1. `java -cp ETL-0.1.0.jar ProcessMorphLog folderPath outputPath`
  * `folderPath` is the directory with the morph output logs
  * `outputPath` is the output directory for the processed results of each query as a `q$i.csv` file where $i is a number from 1 to 10
2. Output format of the processed logs is `stationName,translationTime,executionTime,totalTime`.