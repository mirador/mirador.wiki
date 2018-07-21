# Creating Mirador's JAR

Mirador can be built using [Apache Maven](https://maven.apache.org/), and a POM file including all dependencies is provided for that purpose. You only need to run the following command from the root folder:

```
mvn install assembly:assembly
```

This will generate a mirador.jar file inside the target folder. This jar contains the bytecode of the Mirador classes and all its dependencies, so it can be run by double clicking on it, or by calling:

```
java -jar target/mirador.jar
```

# Building distribution packages

The dist folder includes an ant build file to generate the native packages for macOS, Windows, and Linux. This build process can be launched by typing (after assembling the Mirador jar with Maven):

```
ant
```

inside the dist folder. The build process must be run on each platform separately, and will generate the corresponding packages. In the case of Windows, it will result in zip packages for 32 and 64 bits, as well as 32 and 64 bits installers. On Mac, it will generate a zip file containing a universal app bundle, and a flat installation package file. On Linux, it will output tar.gz files for 32 and 64 bits. In all cases, the Mirador packages include the JRE and are stand-alone. The build script uses [Packr](https://github.com/libgdx/packr) to create these packages.

You need to make sure that the path to the JDK inside the json files in the config subfolder is valid. Also, in order to sign the app bundle and the package installer on Mac, you need to enter your common name of your Developer ID Application and Installer [certificates issued by Apple](https://help.apple.com/developer-account/#/deveedc0daa0) in a file called cert.properties inside dist/macos, like so:

```
certificate.application="Developer ID Application: Some Body (AB1CDE2FJK)"
certificate.installer="Developer ID Installer: Some Body (AB1CDE2FJK)"
```