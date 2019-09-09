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
3. In the _Project Facets_ page, uncheck _CDI_, _JavaServer Faces_ and _JPA_, then click _Apply_;
4. Check them back on and click on the _Further configuration required..._ link that shows up at the bottom of that screen;
5. For the _JPA Facet_, select _Disable Library Configuration_ in the _Type_ field of the _JPA implementation_ section, select _Discover nnotated classes automatically_ in the _Persistent class management_ section and click _Next_ twice;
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

(To be continued...)