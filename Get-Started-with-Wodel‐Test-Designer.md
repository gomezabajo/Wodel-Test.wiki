## Wodel-Test Designer Tutorial

The goal of this tutorial is to present Wodel-Test Designer through a simple example. You can download a zipped version of the project [here](https://gomezabajo.github.io/Wodel-Test/zip/designer.zip), or create a new one within in your Eclipse workspace using the File → New → Other → Wodel → New Wodel Project and select the Wodel-Test extension from the drop-down list.

## Introduction

In this tutorial you will help you to create your first Wodel-Test Designer project, design the MuT tool for the target domain, and see all the features that Wodel-Test Designer provides to ease the development of MuT tools.

## Audience

This tutorial is designed for developers of MuT tools and Domain-Specific languages that are interested on improving the MuT tool development process.

This tutorial will bring at intermediate level of expertise, where you will be able to use the Wodel-Test Designer IDE to design and develop domain-specific MuT tools, and deploy them. From this level, you can reach a higher level of expertise, understanding how to use Wodel-Test Designer with different domains.

## Prerequisites

A basic understanding of EMF is recommended. If you need more information about EMF, please follow the tutorial available [here](https://eclipsesource.com/blogs/tutorials/emf-tutorial/).

As the examples provided have been created using the Eclipse IDE, a basic understanding of it is also recommended.

## Installing Wodel-Test Designer

Wodel-Test Designer is available as an Eclipse plugin. Download the Eclipse Modeling Tools IDE latest release [here](https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/2024-09/R/eclipse-modeling-2024-09-R-win32-x86_64.zip).

Then, please uncompress the Eclipse IDE within your local disk and proceed with the Wodel-Test Designer installation.

Install Wodel-Test Designer by choosing Help → Install New Software... within the Eclipse IDE. You will need to add the following software site:

[https://gomezabajo.github.io/Wodel/Wodel-Test/update-site/designer](https://gomezabajo.github.io/Wodel/Wodel-Test/update-site/designer)

![Wodel-Test Designer update-site](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-update-site.png)

Select and install Wodel-Test Designer (Wodel + Wodel-Test).

![Wodel-Test Designer installation](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-install.png)

Then, press finish.

![Wodel-Test Designer installation](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-install-2.png)

Next, you need to trust the authorities providing the software for Wodel-Test Designer ([Pablo Gómez](https://github.com/gomezabajo) from [Universidad Autónoma de Madrid](https://www.uam.es/uam/inicio)) and [AnATLyzer](https://anatlyzer.github.io/) ([Jesús Sánchez](https://github.com/jesusc), from [University of Murcia](https://www.um.es/)).

![Wodel-Test Designer trust authorities](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-install-3.png)

Please note that Wodel-Test Designer only uses AnATLyzer in case the target of the current MuT tool creator is to extend the [Wodel-Test for ATL MuT Tool](https://gomezabajo.github.io/Wodel-Test/dropdown/Wodel-Test%20plugins_Wodel-Test%20for%20ATL/) example provided.

Next, please trust the unsigned content and proceed:

![Wodel-Test Designer trust unsigned content](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-install-4.png)

Finally, if you get this pop-up message after following these steps, then you have succeeded with the Wodel-Test Designer installation. Click restart to complete the installation.

![Wodel-Test Designer installation succeeded](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/software-update.png)

Alternatively, you can download this [Eclipse + Wodel-Test Designer](https://www.dropbox.com/s/tmtsjanssno06sq/eclipse.zip?dl=0) already installed (Windows version only).

### Java 11 configuration within Eclipse (only when your purpose is to create new MuT tools using Wodel-Test Designer)

You also need to have installed the [Java 11 JDK](https://www.oracle.com/es/java/technologies/javase/jdk11-archive-downloads.html) in your local machine. If your purpose using Wodel-Test Designer is only test the provided examples and not to create new MuT Tools using the framework, you can omit this.

![Java 11 JDK](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/java-11.png)

Next there are a few tips on how to configure your Eclipse environment to use Java 11. remember that this is only required in case you need to create new MuT Tools using Wodel-Test Designer.

Please, select the menu entry Window → Preferences → Java → Compiler and set the 'Compiler compliance level' value to 11. 

![Compiler compliance level](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/compiler-compliance-level-11.png)

Next, we add the Java 11 JDK installation path as the Eclipse JRE in use for the current workspace.

![Eclipse installed JREs](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/installed-jres-add-new.png)

![Eclipse installed JREs](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/add-new-jre.png)

![Eclipse add new JRE](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/new-jre-type.png)

![Eclipse JRE 11 definition](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/jre-11-definition.png)

Next, we select this JRE 11 we have added in the previous steps as the current JRE for the workspace in use and we click 'Apply and Close' at the bottom.

![Eclipse JRE 11 selection](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/select-jre-11.png)

Next, we reopen the preferences view and we select this JRE 11 as the default JRE used within this workspace. Lastly, we click 'Apply and Close' at the bottom of this window too and we have Java 11 already properly configured within the current Eclipse workspace.

![Eclipse JRE 11 by default](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/jre-11-by-default.png)

## Creating a new MuT Tool using Wodel-Test Designer

### Create a new Wodel-Test Designer project

The first step is to create a new Wodel project with the Wodel-Test extension by choosing File → New → Other... from the main menu. The dialog offers a couple of different project types. Select New Wodel Project from the category Wodel.

![Create a Wodel project](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-new-project.png)

Now we select the Wodel-Test extension from the drop-down list provided and continue via Next.

![Select Wodel-Test extension](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-new-project-2.png)

The Wizard will guide you through the new Wodel-Test Designer project creation process. You must introduce the domain meta-model to let the Wodel-Test Designer engine load it.

![Meta-model selection](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-meta-model.png)

Next press finish.

![Meta-model load](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-meta-model-load.png)

Lastly, accept to add the Xtext nature to the project.

![Xtext nature](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-xtext-nature.png)

### Configure the corresponding domain specifications within the new Wodel-Test Designer project

A Wodel-Test Designer project allows to the MuT Tool creator to include the domain meta-model and the T2M and M2T transformations in case the domain artifacts are textual. 

The Wodel-Test Designer project allows to define the interesting mutation operators and their intended execution schedule through the Wodel DSL, and the corresponding mechanisms to execute the domain artifacts and to execute the test suites. 

In addition, the Wodel-Test Designer IDE includes code completion and code validation within the provided editors of the Wodel DSL and the Java language.

The model-based [Wodel DSL editor](https://gomezabajo.github.io/Wodel/) for model mutation eases the definition of mutation operators using a smooth and unified syntax for any domain.

![Wodel DSL editor](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-editor.png)

We can easily test if our mutation operators are working as expected by means of the integrated Wodel tool for model mutation. We can create a sample artifact of our domain and test the mutation operators against it. To generate the mutants from this Wodel-Test Designer IDE, we need to right-click on the .mutator file, next click on the context menu 'Wodel...' and lastly, click on 'Execute mutations'.

![Mutant generation by means of the Wodel Tool](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-wodel.png)

The Wodel-Test Designer framework provides an extension point (class WodelTest.java) to include there the specific ingredients to generate the corresponding MuT tool, like T2M and M2T transformations, how to execute the corresponding generated mutants against the test suites, and so on.

![Wodel-Test Java class](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-java.png)

In this example of a [MuT Tool for Logic or Digital Circuits](https://gomezabajo.github.io/Wodel-Test/dropdown/Wodel-Test%20plugins_Wodel-Test%20for%20Logic%20Circuits/), we can benefit from this extension and include a Java class to handle these Logic Circuit artifacts.

![Wodel-Test for Logic Circuits](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-java-3.png)

### Synthesis of the new MuT Tool update-site installer

When we have already configured the specifications of the new MuT Tool, we can proceed to generate its installer. The Wodel-Test Designer framework provides some automatic mechanisms to ease this process.

To generate an Eclipse update-site installer for the current MuT Tool configuration, we need to right-click on the .mutator file, next click on the context menu 'Wodel-Test...' and lastly, click on 'Generate Wodel-Test update-site'.

![Update-site generation by means of the Wodel-Test Designer framework](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-wodel-test.png)

Next, when the process to generate the feature and update-site plugin projects is finished, we are ready to compile the new MuT tool and generate the update-site package ready to be installed.

![Update-site plugin project](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-generated-update-site.png)

Then we synchronize the feature plugin project included within the update-site.

![Feature synchronizing](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-synchronize-update-site.png)

Lastly, we compile the included feature plugins to generate the update-site installer. This is a collection of Eclipse compatible .jar libraries including the specified configurations for the MuT Tool ready to be installed in a different Eclipse IDE and used by the testers.

![Update-site build](https://gomezabajo.github.io/Wodel-Test/assets/img/tutorial/wodel-test-designer-synchronize-build-all.png)