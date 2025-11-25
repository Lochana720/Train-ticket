# Quick run (Java 21)

This project is a Java web application (JSP/Servlet). I installed JDK 21 into the workspace and added a minimal `pom.xml` so you can run it quickly with Maven + Jetty.

Steps to run locally (Windows):

1. Ensure you have Maven installed (or use your IDE's Maven). If not installed, get it from https://maven.apache.org/download.cgi and add `mvn` to your PATH.

2. Use the JDK 21 I installed at `C:\Users\User\\.jdk\jdk-21.0.8\` or set your `JAVA_HOME` to that path. Example PowerShell:

```powershell
setx JAVA_HOME "C:\Users\User\\.jdk\jdk-21.0.8"
$env:JAVA_HOME = "C:\Users\User\\.jdk\jdk-21.0.8"
mvn -v
```

3. From the project root, run Jetty via Maven (this uses `WebContent` as the webapp folder):

```powershell
mvn clean package
mvn jetty:run
```

4. Open http://localhost:8080/ in your browser.

Notes:
- The `pom.xml` sets Java source/target to 21 and uses the `jetty-maven-plugin` pointing at `WebContent`.
- If you prefer Tomcat, you can build the WAR (`mvn package`) and deploy `target/*.war` into Tomcat's `webapps`.
- I skipped adding a full Maven wrapper to keep this quick. If you want, I can add the Maven Wrapper (`mvn -N io.takari:maven:wrapper`) next.

If you want me to run the automated OpenRewrite upgrade after this, I can create the Maven wrapper and re-run `generate_upgrade_plan`.
