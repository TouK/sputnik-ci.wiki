Sputnik supports Java, Groovy, Scala and Python projects build with Maven or Gradle.
This tutorial shows how to configure and use Sputnik in a few simple steps.
  * [Configure Sputnik with GitHub account](#configure-sputnik-with-github-account)
    * [Login to Sputnik with GitHub account](#login-to-sputnik-with-github-account)
    * [Authorize Sputnik to use your GitHub account](#authorize-sputnik-to-use-your-github-account)
    * [Detect and select GitHub repositories](#detect-and-select-github-repositories)
  * [Configure repository settings] (#configure-repository-settings)
    * [Choose build tool](#choose-build-tool)
    * [Choose CI Service](#choose-ci-service)
    * [Select static analysis tools](#select-static-analysis-tools)
    * [Get Badge Link](#get-badge-link)
  * [Build Project and read Sputnik report](#build-project-and-read-sputnik-report)

### Configure Sputnik with GitHub account

#### Login to Sputnik with GitHub account
Go to http://sputnik.ci to log into Sputnik with GitHub account:

![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_10.png)

#### Authorize Sputnik to use your GitHub account
Sputnik reports analyses of code in GitHub, so it needs to have an access to your GitHub account:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_15.png)

#### Detect and select GitHub repositories
Go to http://sputnik.ci/app, press Sync Repos to list your GitHub repositories. Then select projects you want to use Sputnik with:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_20.png)

### Configure repository settings
You can configure your repository settings by pressing the button as shown below:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_repos_settings_button.png)

Once you choose a project you'll be asked to follow a wizard that will help you configure the settings:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_wizard_intro.png)

#### Choose build tool
Sputnik supports projects built with Maven or Gradle:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_wizard_build.png)

#### Choose CI Service
You can choose Travis-CI or CircleCI as your continuous integration service. You''ll be given hints how to modify .travis.yml or circle.yml to launch Sputnik on pull request: 
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_wizard_ci.png)

#### Select static analysis tools
For a selected project you can choose tools that will be applied in the code analysis. You can check [CheckStyle](http://checkstyle.sourceforge.net), [PMD](https://pmd.github.io), [Findbugs](http://findbugs.sourceforge.net), [jslint](http://www.jslint.com/), [jshint](http://jshint.com/), [Scalastyle](http://www.scalastyle.org/), [Codenarc](http://codenarc.sourceforge.net/), [Sonar](http://www.sonarqube.org/):
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_50.png)

#### Get Badge Link
Finally put badge link in README.md to show github users that you use Sputnik:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_wizard_badge.png)

Build Project and read Sputnik report
---------------------------------------
On every pull-request Sputnik initiates analyses of code that has been changed since the previous build.
Report of the analysis is available in Sputnik or in GitHub.
If any Sputnik rule - i.e. Checkstyle, PMD, FindBugs, Scalastyle, CodeNarc etc. - is violated you should expect to see comments in GitHub:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_55.png)

All reports are also available in Sputnik:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_65.png) 

When Sputnik does not detect any further violations you should expect to see such a summary:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_60.png)