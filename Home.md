# Oxygen Maven project plugin

Welcome to the Oxygen Maven Project plugin documentation wiki.

This plugin offers a project view adapted to maven projects. If you open an Oxygen project that is located in the same directory than a pom.xml file, it is supposed to be a Maven project, and the Maven Project view is fill with content.  
It requires Oxygen Developer 20.1 at least.

The main difference with standard Project view is that packages are not rendered as tree directories, but as java packages entries, with files in :
[[https://github.com/cmarchand/oxygen-maven-project-support/blob/master/src/site/images/package-view.png|alt=Package view]]

Another important feature is that a lot of files are filtered, and not show in maven view. `target/` directories are ignored by default, but this can be changed with the check box located in bottom part of the view :
[[https://github.com/cmarchand/oxygen-maven-project-support/blob/master/src/site/images/target-hidden.png|alt=Target ignored]]

When the checkbox is clicked, maven project view is reloaded, and view updated.