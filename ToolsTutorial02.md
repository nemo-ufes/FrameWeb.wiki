Welcome to the FrameWeb Tools Tutorial. This is part 02 of the tutorial, so if you got here directly you might want to start from [the beginning of the tutorial](ToolsTutorial01).


## FrameWeb Tools Tutorial, Part 02: using the editor

In this part of the tutorial, we will activate the FrameWeb Facet in our project and create FrameWeb models that represent a simple new feature for the Oldenburg system: student registration.


### Activate the FrameWeb Facet

Once the FrameWeb Tools have been installed and Eclipse restarted, we need to activate the FrameWeb Facet in our project, as follows:

1. In the _Project Explorer_, right-click the _oldenburg_ project and select _Properties_;
2. In the _Project Facets_ page, select _FrameWeb Editor_ and click _Apply and Close_.

At this point, there might be a problem: the _FrameWeb Editor_ facet does not show at the _Project Facets_ page. When I investigated this problem, I found out that it doesn't show because it's not supported by the target runtime WildFly 17.0 created when you follow the instructions in the [JButler wiki](https://github.com/dwws-ufes/jbutler/wiki/Tutorial00). I don't know if there's something we need to fix at FrameWeb Tools or if it's a problem with JBoss Tools. Regardless, there is a workaround. Follow these steps:

1. In the _Project Explorer_, right-click the _oldenburg_ project and select _Properties_;
2. In the _Targeted Runtimes_ page, uncheck _WildFly 17.0 Runtime_;
3. In the _Project Facets_ page, uncheck, _JavaServer Faces_ and _JPA_, then click _Apply_;
4. Check them back on and click on the _Further configuration required..._ link that shows up at the bottom of that screen;
5. For the _JPA Facet_, select _Disable Library Configuration_ in the _Type_ field of the _JPA implementation_ section, select _Discover nnotated classes automatically_ in the _Persistent class management_ section and click _Next_;
6. For the _JSF Capabilities_, also select _Disable Library Configuration_ in the _Type_ field of the _JSF Implementation Library_, make sure the _URL Mapping Patterns_ contains the `*.xhtml` pattern and click _OK_;
7. Click _Apply and Close_. Your project should have errors due to the fact that Eclipse is no longer including the libraries from WildFly (our former targeted runtime). To fix that, open _pom.xml_ and add the following dependency: 
    ```xml
    <dependency>
        <groupId>javax</groupId>
        <artifactId>javaee-api</artifactId>
        <version>8.0</version>
        <scope>provided</scope>
    </dependency>
    ```
8. It should all be working now (if errors persist, try _Maven > Update Project..._). Deploy _oldenburg_ on WildFly and see that it still works;
9. You can now go back to the project's _Properties_, _Project Facets_ page, select _FrameWeb Editor_ and click _Apply and Close_.

If everything went well, you should see two new files in your project: _Configuration.frameweb_ and _Model.frameweb_.


### Import the Templates

The FrameWeb Tools use templates for code generation (which we will see in the next step). Such templates also define primitive types and classes from the API of your programming language of choice (e.g., Java has `int`, `double`, `String`, etc.) to be used as types of attributes in different models, as well as tags from your visual component library of choice (e.g., PrimeFaces has `dataTable`, `inputText`, `password`, etc.). Hence, we need to import these template files into our project. Here is how this is currently done:

1. As a suggestion to keep things organized, create a folder called _frameweb_ in the _oldenburg_ project;
2. Visit the [nemo-ufes/FrameWeb](https://github.com/nemo-ufes/FrameWeb) source code repository and clone or download it;
3. In the cloned/downloaded repository, look for the _languages_ folder and copy the _Java.frameweb_ file to the _frameweb_ folder in your project;
4. Then, look for the _frameworks_ folder and copy the _jbutler_ folder to the _frameweb_ folder in your project;
5. The FrameWeb Tools should load the templates automatically.

The _jbutler_ template contains tags and templates to be used with a [JButler](https://github.com/dwws-ufes/jbutler) project, considering the Java EE standards JSF, CDI, EJB and JPA, the visual components library [PrimeFaces](https://www.primefaces.org) and [AdminFaces](https://adminfaces.github.io/site/) theme.


### Create your models

We're all set to create some FrameWeb models now. Currently, to open the FrameWeb Editor, one must follow these steps:

1. Click on the menu _Window > Perspective > Open Perspective > Other..._, choose the _Sirius_ perspective and click _Open_;
2. Using the gray triangle, expand the _Model.frameweb_ file from the _oldenburg_ project;
3. Right-click the _Project_ element and click on _New Representation > new FrameWeb Project_ menu;
4. Give a name to your project (or keep the default value) and click _OK_;
5. The FrameWeb Editor will open, showing all the templates that have already been loaded (_Java_ and _JButler_ templates), as well as the _FrameWeb Configuration_. The figure below shows an example of a newly created project open in the FrameWeb Editor (boxes have beem moved closer together);
6. To create a given model, click on the type of model at the palette at the right-hand side of the editor and click on an empty space of the editor. Then, double click the package that is automatically added there and click _OK_.

![The FrameWeb Editor opened, showing an overview of the project once it has just been created.](https://raw.github.com/wiki/nemo-ufes/FrameWeb/images/tutorial-eclipse-frameweb-editor-overview.png)

(To be continued...)