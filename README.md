# demo

Simple Maven Java demo project (com.example.App).

## Prerequisites
- JDK 8+ (recommended JDK 11)
- Maven 3.6+
- Docker (optional, for container image)

> Note: If you see "Source option 7 is no longer supported", update `pom.xml` to use Java 8+ (set `maven.compiler.source`/`maven.compiler.target` to `1.8` or use `maven.compiler.release`).

## Build
Run tests and package:
```bash
mvn clean package
```

## Run
Run the built jar (set Main-Class in `pom.xml` if needed):
```bash
java -jar target/demo-1.0-SNAPSHOT.jar
```
Or run without packaging:
```bash
mvn exec:java -Dexec.mainClass="com.example.App"
```

## Test
```bash
mvn test
```

## Docker
Suggested Dockerfile (multi-stage). Build and run:
```bash
docker build -t demo:latest .
docker run --rm -p 8080:8080 demo:latest
```
Adjust port mapping if your app uses a different port.

## Git
Push to GitHub:
```bash
git remote add origin <repo-url>
git branch -M main
git push -u origin main
```

## Troubleshooting
- Compilation errors about source/target: update `pom.xml` as noted above.
- Authentication errors pushing to GitHub: use PAT or SSH key.

## License
MIT
```// filepath: d:\Jenkins\demo\README.md
# demo

Simple Maven Java demo project (com.example.App).

## Prerequisites
- JDK 8+ (recommended JDK 11)
- Maven 3.6+
- Docker (optional, for container image)

> Note: If you see "Source option 7 is no longer supported", update `pom.xml` to use Java 8+ (set `maven.compiler.source`/`maven.compiler.target` to `1.8` or use `maven.compiler.release`).

## Build
Run tests and package:
```bash
mvn clean package
```

## Run
Run the built jar (set Main-Class in `pom.xml` if needed):
```bash
java -jar target/demo-1.0-SNAPSHOT.jar
```
Or run without packaging:
```bash
mvn exec:java -Dexec.mainClass="com.example.App"
```

## Test
```bash
mvn test
```

## Docker
Suggested Dockerfile (multi-stage). Build and run:
```bash
docker build -t demo:latest .
docker run --rm -p 8080:8080 demo:latest
```
Adjust port mapping if your app uses a different port.

## Git
Push to GitHub:
```bash
git remote add origin <repo-url>
git branch -M main
git push -u origin main
```

## Troubleshooting
- Compilation errors about source/target: update `pom.xml` as noted above.
- Authentication errors pushing to GitHub: use PAT or SSH key.

## License
MIT