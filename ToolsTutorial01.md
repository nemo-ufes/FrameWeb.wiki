Welcome to the FrameWeb Tools Tutorial. This tutorial will guide you to use FrameWeb to model a simple feature of a simple Web-based Information System (WIS): the Oldenburg Workshop Simulator, an application that allows professors teaching Research Methodology classes to simulate a Workshop in which the students will peer review project assignments from their classmates.


## FrameWeb Tools Tutorial, Part 01: installation and preparations

In this part of the tutorial, we will develop the base system on top of which we will use FrameWeb tools to generate code for a new feature. Then, we will install the FrameWeb Tools on top of Eclipse in order to use them.


### Develop the base Oldenburg system

First, you should follow the instructions in the [JButler wiki](https://github.com/dwws-ufes/jbutler/wiki/Tutorial00) and develop the Oldenburg WIS at least up until the end of [step 3 (internationalize the application)](https://github.com/dwws-ufes/jbutler/wiki/Tutorial03).

If you don't want to go through all those steps, you should create your own Eclipse project for a WIS that uses [JPA](https://docs.oracle.com/javaee/6/tutorial/doc/bnbpz.html) [CDI](https://docs.oracle.com/javaee/6/tutorial/doc/gjbnr.html), [EJB](https://docs.oracle.com/javaee/6/tutorial/doc/bnblr.html), [JSF](https://docs.oracle.com/javaee/6/tutorial/doc/bnaph.html) and [PrimeFaces](https://www.primefaces.org/). I also recommend using [AdminFaces' Admin Template](https://github.com/adminfaces/admin-template). Alternatively, you could try to use the [Oldenburg code](https://github.com/dwws-ufes/jbutler/tree/main/tutorial/oldenburg) that is available at the [JButler repository](https://github.com/dwws-ufes/jbutler/). However, you will need the [Eclipse IDE for Enterprise Java Developers](http://www.eclipse.org/downloads/) to install FrameWeb Tools and all the other tools mentioned in the [JButler wiki](https://github.com/dwws-ufes/jbutler/wiki/Tutorial00) if you intend to deploy the generated code.


### Install Sirius

The FrameWeb Editor is based on [Eclipse Sirius](https://www.eclipse.org/sirius/), so we need to install that first, as follows:

1. Open Eclipse;
2. Click on the menu _Help > Eclipse Marketplace..._;
3. In the _Find:_ field, type `Sirius` and click _Go_;
4. Locate _Sirius 6.4_ (or a more recent version) and click _Install_, then _Confirm_;
5. Select _I accept the terms of the license agreements_ and click _Finish_;
6. After the installation, restart Eclipse.

If Eclipse complains that the _samples_ feature of Sirius is not available, uncheck that item from the list of things to install and try to install everything else.



### Install FrameWeb Tools

To install FrameWeb Tools, follow these steps:

1. Open Eclipse;
2. Click on the menu _Help > Install New Software..._
3. In the _Work with:_ field, type `http://dev.nemo.inf.ufes.br/framewebplugin/` and press Enter;
4. Unmark the checkbox _Group items by category_;
5. Mark the checkbox for all FrameWeb Tools that show in the list (see figure below);
6. Click _Next_ twice, select the _I accept the terms of the license agreement_ option and then click _Finish_;
7. After the installation, restart Eclipse.

![Installing FrameWeb Tools from the FrameWeb Eclipse Update Site.](https://raw.github.com/wiki/nemo-ufes/FrameWeb/images/tutorial-eclipse-install-frameweb-plugins.png)

[Next: using the editor](ToolsTutorial02)

