##Convert S2SML to R2RML

1. `git clone https://github.com/eugenesiow/lsd-ETL.git`
2. You need to have [maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) installed.
3. `cd lsd-ETL`
4. `mvn dependency:copy-dependencies package`
5. `cd target`
6. `java -cp ETL-0.1.0.jar S2RDriver folderPath outputPath`
  * `folderPath` is the directory of S2SML mappings in `.nt` format to convert
  * `outputPath` is the directory whereby R2RML in `.ttl` format will be produced