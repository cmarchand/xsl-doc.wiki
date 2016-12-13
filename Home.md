#xsl-doc

**xsl-doc** generates XSL documentation as a static HTML site, as javadoc does for java sources.

It is based on xd:doc oXygen namespace documentation, but can be enhanced to support other documentation languages.

You'll find an example in pom exec plugin, attached here :

    java -classpath <cp> top.marchand.xml.xsl.doc.GauloisPipeRunner <project.name> \
        fr.efl.chaine.xslt.GauloisPipe --config cp:/xsl-doc_gp.xml --instance-name XSL-DOC \
        PARAMS outputFolder=<output folder URL> sources=<sources of XSL> basedir=<project basedir>

Where

 * **project.name** is the project name you want to see in your documentation header
 * **output** folder is the URI of the folder to write documentation (file:/... form)
 * **basedir** is the project basedir, as an absolute file path (/home/cmarchand/devel/myproject)
 * **sources** is a **basedir** relative path to source directory where XSL are

#Warning

It seems this release does not works under Windows. I have to improve it seriously.