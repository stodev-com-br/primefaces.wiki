# Getting Started

## Overview
PrimeFaces Designer is a sass based theme api for developing PrimeFaces themes. The bundle consists of an application containing the visual editor, sass api, all pre-built themes and a sample page with various components to test while designing your theme. The tool can be used in two ways; first approach is the visual ui theme editor and other one is editing the sass variables directly from the code.

The designer is implemented as a maven web application featuring various components to test your theme during the design process. It has a built-in jetty server so to run the application locally, extract the contents of the designer zip file and run the following command.

```bash
mvn clean jetty:run
```

Then navigate to [http://localhost:8080/designer](http://localhost:8080/designer) to access the application in your 
local environment, now it is time to create your own theme.

## Visual Editor

The visual editor offers an easy way for rapid prototyping so that a theme can be designed on the fly using UI elements such 
as color pickers. Once the theme is ready, the download option generates a theme.css file that can be included in your 
project. Note that visual editor uses a small subset of the actual sass api, for more advanced cases such as implementing 
a style guide, code editor should be preferred.

## Code Editor

Code editor mode is enabled by changing the `JSF_APP_EDITOR` variable in web.xml configuration file located in the 
`src/main/webapp/WEB-INF` folder. The default value is `visual` and `code` should be set instead to design a theme with 
the sass api directly.

```xml
<context-param>
    <param-name>primefaces.JSF_APP_EDITOR</param-name>
    <param-value>code</param-value>
</context-param>
```

Code mode requires SASS to be installed at the command line, refer to the [SASS documentation](https://sass-lang.com/install) 
for installing instructions.

A built-in base theme named `primefaces-mytheme` is available to get started with your own theme using 500+ variables. 
To begin with navigate to the `src/main/webapp/resources/primefaces-mytheme` folder that includes the following artifacts;

* **src/main/webapp/resources/primefaces-mytheme/**
    * **_fonts.scss:** Definition of the @font-face of the theme
    * **_variables.scss:** List of variables to create your own theme
    * **_extensions.scss:** Customizations to the theme
    * **theme.scss:** Main theme file that imports the scss files required for the theme
    
A theme.css file needs to be generated whenever a file imported by the theme.scss is changed, this is done by the 
following SASS command.

```bash
sass --update src/main/webapp/resources:src/main/webapp/resources
```

Watch mode is handy so that sass listens to your changes and generates the css automatically.

```bash
sass --watch src/main/webapp/resources:src/main/webapp/resources
```

You may now start designing your own theme by changing the variables such as $primaryColor, once the theme.css file is 
generated, use the components menu at the sidebar to view your theme.

## Full List of SASS Variables

A wide range of variables are available to customize different aspects of the components such as colors, margins and paddings. Refer to the [API documentation](https://www.primefaces.org/designer/api/primefaces/10.0.0/) for details on each variable.

## Customization

Designer API is located inside the resources/designer folder and an actual theme imports _fonts, _extensions, _variables 
and the main _core.scss from the designer folder. In case you need to make structural changes to the design system, 
add these changes to the _extensions.scss files instead of editing the .scss files inside the designer folder to avoid 
any maintenance issues. Designer is updated periodically for improvements and updating is done by replacing the designer 
folder only. For seamless updates, never edit the designer folder as _extensions.scss file is created for this purpose.

### Font Family

Font of the theme is configured with the following steps.

<ul>
    <li> Place the font artifacts such as eot, woff files inside the fonts.</li>
    <li>Define the font-face and import the font files using the JSF resource el expression.</li>
    <li>Change the $fontFamily at _variables.scss.</li>
</ul>

Following example uses Roboto font for the theme.

#### _fonts.scss

```scss
/* roboto-300 - latin */
@font-face {
font-family: 'Roboto';
font-style: normal;
font-weight: 300;
src: url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-300.eot']}"); /* IE9 Compat Modes */
src: local('Roboto Light'), local('Roboto-Light'),
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-300.eot']}#iefix") format('embedded-opentype'), /* IE6-IE8 */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-300.woff2']}") format('woff2'), /* Super Modern Browsers */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-300.woff']}") format('woff'), /* Modern Browsers */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-300.ttf']}") format('truetype'), /* Safari, Android, iOS */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-300.svg']}#Roboto") format('svg'); /* Legacy iOS */
}

/* roboto-regular - latin */
@font-face {
font-family: 'Roboto';
font-style: normal;
font-weight: 400;
src: url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-regular.eot']}"); /* IE9 Compat Modes */
src: local('Roboto'), local('Roboto-Regular'),
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-regular.eot']}#iefix") format('embedded-opentype'), /* IE6-IE8 */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-regular.woff2']}") format('woff2'), /* Super Modern Browsers */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-regular.woff']}") format('woff'), /* Modern Browsers */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-regular.ttf']}") format('truetype'), /* Safari, Android, iOS */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-regular.svg']}#Roboto") format('svg'); /* Legacy iOS */
}

/* roboto-700 - latin */
@font-face {
font-family: 'Roboto';
font-style: normal;
font-weight: 700;
src: url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-700.eot']}"); /* IE9 Compat Modes */
src: local('Roboto Bold'), local('Roboto-Bold'),
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-700.eot']}#iefix") format('embedded-opentype'), /* IE6-IE8 */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-700.woff2']}") format('woff2'), /* Super Modern Browsers */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-700.woff']}") format('woff'), /* Modern Browsers */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-700.ttf']}") format('truetype'), /* Safari, Android, iOS */
    url("\#{resource['primefaces-mytheme:fonts/roboto-v15-latin-700.svg']}#Roboto") format('svg'); /* Legacy iOS */
}
```

#### variables/_common.scss

```scss
$fontFamily:"Roboto","Helvetica Neue",sans-serif;
```

### Theme Size

Component sizes including the font-sizes, margins and paddings are defined using em units which allows changing the 
overall size, as a result changing the $fontSize variable is enough to scale the components. Default is 14px and example 
below creates a bigger theme based on a scale of 16px.

#### variables/_common.scss

```scss
$fontSize:16px;
```

## Build

Once the theme is ready for use, run the following maven command to generate a jar file to use in your actual application.

```bash
mvn clean install -P build
```

This command generates a file called primefaces-mytheme-{version}.jar under the target folder. You may now use this theme 
by including the jar file to the classpath of your application and configure it as your theme of choice with a context parameter.

```xml
<context-param>
    <param-name>primefaces.THEME</param-name>
    <param-value>mytheme</param-value>
</context-param>
```
