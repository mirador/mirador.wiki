Mirador can be built using ant, and an ant build script is provided for this purpose. It is located inside the dist folder, and in order to build and package Windows and Mac OS X versions of the sofware, the following command can be run from the command line:

```
ant dist
```

You also need to write a local.properties file inside dist, with some basic information for ant to resolve the dependencies and sign the software on OS X:

```
processing.dir=path-to-local-processing-repo
miralib.dir=path-to-local-miralib-repo
mui.dir=path-to-local-mui-repo
certificate.signer='common-name-of-apple-developer-id'
```

The latest version of the JDK needs to be installed, and if the build process is successful then you should get two zip packages inside dist, one for Mac and the other for Windows.