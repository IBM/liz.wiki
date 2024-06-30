# Manual AVT Testing

The [IBM Equal Access Toolkit](https://www.ibm.com/able/toolkit/) provides tools for accessibility verification testing (AVT) an application. One of these tools is a [browser plug-in](https://www.ibm.com/able/toolkit/tools#develop) that allows to scan pages for accessibility issues.

Download and install the extension to the browser of your choice. After having installed the extension browse to the location of the `Installation Assistant for Linux on IBM Z` at [this location](https://pages.github.ibm.com/linuxonz/liz/#/).

Once there open the developer tools of your browser and navigate to the extension page of the accessibility assessment tool. There you should find a blue `Scan` button. Execute a scan for every page of the application to make sure non of the application pages exposes an accessibility error.

If there are any errors review them on the generated report and have them fixed as necessary. There shall be no violations.

![image](https://github.com/IBM/liz/assets/659775/da003a9e-953b-42e4-9c47-b3f7ecf6f8e6)


# Automated AVT Testing

There exists a JavaScript [library](accessibility-checker) that can be used together with Jest so that it can be run as part of a CI/CD pipeline.
