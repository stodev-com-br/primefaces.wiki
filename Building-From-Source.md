PrimeFaces uses maven as the build tool.
The minimal Java Development Kit (JDK) version to build PrimeFaces is 8.

## Building PrimeFaces 

### Building PrimeFaces Snapshots

Next thing to do is to build PrimeFaces itself, clone the code with git, cd to the primefaces folder and run maven build. Github master branch similar trunk branch in SVN. Building from master will result into SNAPSHOT version of current development. 

`git clone https://github.com/primefaces/primefaces.git`

`cd primefaces`

`mvn clean install`

### Building PrimeFaces Release versions

If you would like to build release versions of PrimeFaces from sources, you can use release tags. Follow the steps below to check out 6.0 release.

`git clone https://github.com/primefaces/primefaces.git`

`cd primefaces`

`git fetch --tags`

`git checkout 6_0`

`mvn clean install`

Use `6_0` for 6.0 release, and so on.

### How to minimize resources?

`mvn clean install -Prelease` will minimize resources, and create a javadoc jar as well as a sources jar. It will also create the JavaScript API docs in the `docs/jsdocs` directory.

### How to test the JavaScript API docs? (since 9.0)

If you made a change in a JavaScript file, you need to make sure you also updated the doc comments properly. Otherwise, the travis CI build will fail when you make a pull request. To check whether you made a mistake, run the following command:

`mvn clean install -Pjsdoc`

This will create the type declaration file and the API docs in `target/type-declaration/jsdocs`. Open the `target/type-declaration/jsdocs/index.html` in a browser to preview your changes. (Please note that the search bar to the top will not work unless you start a local web server.)

See the [JavaScript API docs readme](../blob/master/src/main/type-definitions/README.md) for more details.

## Pre 7.0
There's a custom maven plugin to generate jsf artifacts. To begin you might need to check out and build PrimeFaces maven-jsf-plugin in case the version used is not available in Prime Repository. 

## Build and Install maven-jsf-plugin before building PrimeFaces
If you already have maven-jsf-plugin in your local maven repository you can skip this step.

`git clone https://github.com/primefaces/maven-jsf-plugin.git`

cd to the maven-jsf-plugin directory

`cd maven-jsf-plugin`

`mvn clean install`

### Component Development
PrimeFaces JSF plugin generates the necessary artifacts including component sources, faces-config.xml, and facelets taglib. Component developers only need to implement the Renderer classes of the components. Component metadata files are defined under src/main/resources-maven-jsf folder.