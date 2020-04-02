Run plugin

Clone source of websync plugin from https://github.com/websyncio/websync-idea
To run the plugin from IntelliJ Idea choose Edit Configuration > Gradle with parameters:
Gradle project: C:\path-to-directory-of\websync-idea
Tasks: :runIde

or click the mouse right button 


When the instance of the IntelliJ Idea is run and the dialog window ‘Welcome to IntelliJ IDEA’ is shown


click button ‘Open’ and select directory C:\path-to-directory-of\websync-idea\supported-frameworks\jdi-x.x.x\
 Wait for the project to opened and INDEXED.

Creating new test project with JDI page objects:

In the IntelliJ Idea follow next steps: 
Click File -> New -> Project -> 
Select menu point Gradle 
Click Next
Select location directory C:\path-to-directory-of\websync-idea\supported-frameworks
Type name of project
Click Finish
Select ‘New Window’ in dialog ‘Open Project’
Add next lines to file build.gradle:
dependencies {
    compile "com.epam.jdi:jdi-light:1.1.15"
    compile "com.epam.jdi:jdi-light-html:1.1.15"
}
Add classes inherited from WebPage and Segment to created project






