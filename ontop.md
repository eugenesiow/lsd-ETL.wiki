## ontop

### SRBench

1. `git clone https://github.com/eugenesiow/lsd-ETL.git`
2. You need to have [maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) installed.
3. `cd lsd-ETL`
4. `mvn dependency:copy-dependencies package`
5. `cd target`
6. `java -cp ETL-0.1.0.jar CreateOntopQueries stationPath mappingFolder outputPath`
7. Start the H2 server.
8. In the outputPath run `./query_ontop.sh`