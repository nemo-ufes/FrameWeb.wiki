Welcome to the FrameWeb Tools Tutorial. This is part 03 of the tutorial, so if you got here directly you might want to start from [the beginning of the tutorial](ToolsTutorial01).


## FrameWeb Tools Tutorial, Part 03: generating code

In this part of the tutorial, we will start from the FrameWeb models that represent a simple new feature for the Oldenburg system, namely: student registration, and generate code for it.


### Configure Code Generation

To be able to generate code, we first need to configure a few paths. Under the _Sirius_ perspective, with your FrameWeb project open (if it's not, expand _Model.frameweb > Project_  and double-click on the main project model), select the _FrameWeb Configuration_, open the _Properties_ view and set the following attributes:

* _Class Extension_: `.java`;
* _FrameWork Definition Path_: `frameweb/jbutler/templates`;
* _Page Extension_: `.xhtml`;
* _Src Path_: `src/main/java`;
* _View Path_: `src/main/webapp`.

The values above should be adjusted if your project is organized differently. For instance, the _FrameWork Definition Path_ should poing to the _templates_ directory you copied from the FrameWeb repository. _Src Path_ and _View Path_ above follow standard convention for Maven projects, pointing to where the Java classes and the Web pages should be generated, respectively.


### Generate the Code

Once FrameWeb is properly configured, generating code is quite easy: right-click any blank space in the FrameWeb editor and select _Generate Source Code_.

Switch to the _Java EE_ perspective and check in the _Project Explorer_ that code has been generated under _Java Resources/src/main/java_ --- Java classes in packages `br.ufes.informatica.oldenburg.core.application` / `controller` / `domain` / `persistence`) --- and _Deployed Resources/webapp_. If any artifact you expected to be generated is not showing in the _Project Explorer_, right-click your project and select _Refresh_.

The code generator produces code that might not be well formatted and might be missing some imports. Right after code generation, I suggest you right-click the _src/main/java_ folder unde _Java Resources_ and select _Source > Organize Imports_. Then, right-click it again and select _Source > Format_. Since Eclipse fixes this quite efficiently, it doesn't make much sense to overcomplicate the code generation templates in order to fix this ourselves.

Unfortunately, the current version of the code generator (at the time of this writing) has a few issues (that are in our plans to fix), namely:

* It generates all web pages at the root of the _View Path_ (in our case, _Deployed Resources/webapp_ which is a shortcut to _src/main/webapp_). If you have multiple navigation models with pages with the same name, I suggest you add prefixes to them in order to avoid collision;
* It currently doesn't take into consideration pre-existing code, which means that if you generate code, edit it and then generate again, the second code generation will overwrite your edits;
* The naming conventions suggested by JButler's templates are due to the code generator not being able to properly read the structure of the UML models (e.g., it should read which interface a service class is implementing instead of guessing it through its name -- `RegistrationServiceBean` -> `RegistrationService`);
* The editor doesn't support generics, so methods that are supposed to receive as parameters or return a collection of some domain class (e.g., `List<Author>`) will be modeled as returning an un-typed collection (e.g., `List`) and, therefore, code will also be generated without the specific type of each collection.


### In case of problems...

In case code has not been generated the way you expected, you could create a new issue in [FrameWeb's issue tracker](https://github.com/nemo-ufes/FrameWeb/issues) so we could try to fix it in the next version of the FrameWeb Tools. Please describe the issue (in English or Portuguese) as detailed as possible so we can try to reproduce it and then develop a fix, if applicable.

For some issues, however, you may be able to fix yourself by adjusting the respective template. In the next part of the tutorial, I'll try to explain the steps I took to adjust the [Spring Boot templates](https://github.com/nemo-ufes/FrameWeb/tree/master/frameworks/spring_boot) produced by [Lucas](https://github.com/lucasrms) in order to create the [JButler Java EE templates](https://github.com/nemo-ufes/FrameWeb/tree/master/frameworks/jbutler) used in this tutorial.

[Next: adding support for a new architecture](ToolsTutorial04)

