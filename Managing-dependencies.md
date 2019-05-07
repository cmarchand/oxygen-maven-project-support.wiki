A maven project usually declares dependencies. In a XML project, dependencies are declared to re-use xml resources declared in other projects.

At XMLPrague 2018, Christophe Marchand & Matthieu Ricaud [introduced a protocol](http://archive.xmlprague.cz/2018/files/xmlprague-2018-proceedings.pdf#page=61) defined to reference resources via an URI, and a catalog generator to implement this protocol. Such catalog could be declared in Oxygen, to let Oxygen use those URIs.

This plugin now adds a protocol handler, to support - without any catalog - this protocol :

    <xsl:import href="dependency:/eu.els.sie.lib.xsl.common+xslLib/xslLib/els-common_files.xsl"/>

This URI points a resource in dependency (`groupId=eu.els.sie.lib.xsl.common`, `artifactId=xslLib`) with path `/xslLig/els-common_files.xsl`.

This allows Oxygen to directly opens the referenced file, if available, as if it were in classpath. To do this, you need to have a Maven installed, and to configure in Oxygen the installation location, as an URL :
[[https://github.com/cmarchand/oxygen-maven-project-support/blob/master/src/site/images/maven-install.png|alt=Maven configuration]]

Be careful, maven installation directory *must* be a URL. A file path, especially under Windows, will not work.

Once this configuration done, when refreshing the view, the plugin builds the project (`mvn compile`), and retrieves all dependencies. There are stored for protocol handler, and to help to insert a resource form a dependency. Maven compile phase *must* succeed to be able to access to dependencies resources.

In an file edited, when cursor is in an *empty href attribute*, a right-click at this location opens a contextual menu, with a top-mot entry call "Dependency resource..." :
[[https://github.com/cmarchand/oxygen-maven-project-support/blob/master/src/site/images/context-mnu.png|alt=Context menu]]

This menu opens a dialog box where all project dependencies are listed, and you can select any resource from any dependency. Double-clicking a resource will insert resource URI in editor, in href attribute.
If you have too much dependencies, you can filter on groupId / artifactId ; this will hide all dependencies where groupId / artifactId does not match filter.
[[https://github.com/cmarchand/oxygen-maven-project-support/blob/master/src/site/images/dlgAdd.png|alt=Adding resource]]

Unfortunately, this protocol is not supported outside Oxygen, and external tools, like XSpec, won't be able to process such URIs. In this case, [generating a catalog](https://github.com/cmarchand/maven-catalogBuilder-plugin/wiki), and [specifying catalog in tool](https://github.com/cmarchand/oxygen-xspec-patch) is the solution.