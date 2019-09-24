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


### Import the Architecture Definition Files

The FrameWeb Tools use a set of files that define the architecture of the project being modeled, including the definition of primitive types and classes from the API of your programming language of choice (e.g., Java has `int`, `double`, `String`, etc.) to be used as types of attributes in different models; tags from your visual component library of choice (e.g., PrimeFaces has `dataTable`, `inputText`, `password`, etc.); and templates for code generation (which we will see in the next step). Hence, we need to import these architecture definition files into our project. Here is how this is currently done:

1. As a suggestion to keep things organized, create a folder called _frameweb_ in the _oldenburg_ project;
2. Visit the [nemo-ufes/FrameWeb](https://github.com/nemo-ufes/FrameWeb) source code repository and clone or download it;
3. In the cloned/downloaded repository, look for the _languages_ folder and copy the _Java.frameweb_ file to the _frameweb_ folder in your project;
4. Then, look for the _frameworks_ folder and copy the _jbutler_ folder to the _frameweb_ folder in your project;
5. The FrameWeb Tools should load the templates automatically.

The _jbutler_ files contain tags and templates to be used with a [JButler](https://github.com/dwws-ufes/jbutler) project, considering the Java EE standards JSF, CDI, EJB and JPA, the visual components library [PrimeFaces](https://www.primefaces.org) and [AdminFaces](https://adminfaces.github.io/site/) theme.


### Create your models

We're all set to create some FrameWeb models now. Currently, to open the FrameWeb Editor, one must follow these steps:

1. Click on the menu _Window > Perspective > Open Perspective > Other..._, choose the _Sirius_ perspective and click _Open_;
2. Using the gray triangle, expand the _Model.frameweb_ file from the _oldenburg_ project in the _Model Explorer_ view;
3. Right-click the _Project_ element and click on _New Representation > new FrameWeb Project_ menu;
4. Give a name to your project (or keep the default value) and click _OK_;
5. The FrameWeb Editor will open, showing all the templates that have already been loaded (_Java_ and _JButler_ templates), as well as the _FrameWeb Configuration_. The figure below shows an example of a newly created project open in the FrameWeb Editor (boxes have been moved closer together);
6. To create a given model, click on the type of model at the palette at the right-hand side of the editor and click on an empty space of the editor. Then, double click the package that is automatically added there and click _OK_.

![The FrameWeb Editor opened, showing an overview of the project once it has just been created.](https://raw.github.com/wiki/nemo-ufes/FrameWeb/images/tutorial-eclipse-frameweb-editor-overview.png)

If you close the editors, to open them back you should again expand the _Model.frameweb_ file from the _oldenburg_ project in the _Model Explorer_ view, expand the _Project_ element inside it and double-click on the model you would like to open.

As stated before, we will implement a simple Registration feature in Oldenburg. In the FrameWeb Entity Model (i.e., in the _domain_ package), we will have a class to represent authors that submit papers to workshops managed by Oldenburg. Here are some tips to create an Entity Model:

* Classes exist inside packages, so the first element you should create is the _Domain Package_;
* Give your _Domain Package_ its proper name (e.g., `br.ufes.informatica.oldenburg.core.domain`) by changing the value of _Name_ in the _Properties_ view that should be showing in the bottom part of the screen. Use that view to change the properties of different elements of the model;
* Use the _DomainClass_ component in the palette to add entities to your model;
* Explore the _Attributes and Methods_ section of the palette to see the types of attributes that can be added to a _DomainClass_. ID, Version, Decimal, dateTime and LOB attributes have their own items. All other attributes should use _Domain Attribute_;
* When using JButler, there's no need to add ID and version attributes to entity classes, as they all implicitly inherit from `PersistentObjectSupport` (in this case make sure you mention it in the documentation).

The figure below shows the Entity Model for our simple example:

![FrameWeb Entity Model for our simple example.](https://raw.github.com/wiki/nemo-ufes/FrameWeb/images/tutorial-frameweb-entity-model.png)

Next, we create and open a Persistence Model. In this model, we create a _Persistence Package_ `br.ufes.informatica.oldenburg.core.persistence` and, inside it, a _DAO Interface_ `AuthorDAO` and a _DAO Class_ `AuthorDAOJPA` that realizes the interface. Our DAO should have a single method that retrieves an author given their e-mail in order to check if an author has already been registered under that e-mail. To add parameters to the method, double click it and a method editor will open. Use the palette to add parameters, the _Properties_ view to set their name and type, then save and close to see it in the Persistence Model using the UML syntax. Also, return types are set using the _Method Type_ property, **not** the _Type_ property.

**Naming convention note:** JButler templates expect all DAO interfaces to have the `DAO` suffix (e.g., `AuthorDAO`) and all implementations to have the same name of their realized interfaces, plus a `JPA` suffix (e.g., `AuthorDAOJPA`). Code generation will work better if you follow this naming convention.

When using JButler, DAO interfaces implicitly inherit from `BaseDAO` and implementations from `BaseJPADAO`. The figure below shows the result for the Persistence Model.

![FrameWeb Persistence Model for our simple example.](https://raw.github.com/wiki/nemo-ufes/FrameWeb/images/tutorial-frameweb-persistence-model.png)

Then we mode on to the Navigation Model, creating a _View Package_ `/core/registration/` and a _Controller Package_ `br.ufes.informatica.oldenburg.core.controller`. Here are some tips to create a Navigation Model:

* Create pages using the _Page_ component at the palette and give them a name without the `.xhtml` extension, as this will be added later by the code generator;
* Create forms using the _UI Component_ component at the palette. Form fields are created with _UIComponentField_ and their type should be one of the tags from your visual component library (in our case, PrimeFaces);
* When selecting the type of the tag from the dropdown list, if you type the name of the Tag the list will be filtered, but you have to start from the beginning (e.g., type `Tag input` to see the different PrimeFaces tags that start with `input`);
* Form fields (_UIComponentField_) can also be added to pages directly;
* To link a page to a form, use the _Navigation Association_ component from the palette (I know, these names are not intuitive at all, we'll work on that...);
* Moving to the controller side, a _Front Controller Class_ can get attributes via _IOParameter_ component and methods via _Front Controller Method_ component from the palette;
* To connect a page or form to a controller, use _Front Controller Dependency_ and select one of the methods from the controller in the the _Method_ property;
* To connect a controller to a page, use the _Result Dependency_ and select one of the methods from the controller in the the _Result Method_ property. Further, click on the _Result Constraints_ section and set the result and AJAX constraints if applicable.

**Naming convention note:** JButler templates expect all controller classes to have the `Controller` suffix (e.g., `RegistrationController`). Code generation will work better if you follow this naming convention.

The figure below shows the result for the Navigation Model.

![FrameWeb Navigation Model for our simple example.](https://raw.github.com/wiki/nemo-ufes/FrameWeb/images/tutorial-frameweb-navigation-model.png)

Finally, we create an Application Model, which will already display our controller class and package and our DAO class and its package. We create an _Application Package_ `br.ufes.informatica.oldenburg.core.application`, with a _Service Interface_ `RegistrationService` and a _Service Class_ `RegistrationServiceBean` that realizes the interface. Using a _ServiceControllerAssociation_ we connect our controller to the service interface. Then, using a _DAOServiceAssociation_ we connect our service class with out DAO. Finally we add a method to the service class, the same way we did in other models before. The figure below shows the result for the Application Model.

![FrameWeb Application Model for our simple example.](https://raw.github.com/wiki/nemo-ufes/FrameWeb/images/tutorial-frameweb-application-model.png)

**Naming convention note:** JButler templates expect all service implementations to have the same name of their realized interfaces, plus a `Bean` or a `Impl` suffix (e.g., `RegistrationServiceBean`). Code generation will work better if you follow this naming convention.


### In case of problems...

In case the model was not able to be built the way you expected, you could create a new issue in [FrameWeb's issue tracker](https://github.com/nemo-ufes/FrameWeb/issues) so we could try to fix it in the next version of the FrameWeb Tools. Please describe the issue (in English or Portuguese) as detailed as possible so we can try to reproduce it and then develop a fix, if applicable.

Try to evaluate, however, if the issue you are facing is due to the fact that you are designing a system to an architecture that is not currently supported by FrameWeb Tools. For more information about this, see the [part 4 of the tutorial](ToolsTutorial04).

[Next: generating code](ToolsTutorial03)

