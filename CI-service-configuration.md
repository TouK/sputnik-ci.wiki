#### Configure CI service
##### Travis-CI
First, make sure the projects that have been checked in Sputnik are also selected in Travis-CI:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_30.png)

Then configure the project so it is built on pull request:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_35.png)

Finally add [.travis.yml](https://raw.githubusercontent.com/TouK/sputnik-test/master/.travis.yml) to your project root directory.

#### CircleCI
Got to https://circleci.com/add-projects and make sure the projects that have been checked in Sputnik are also selected in Circle-CI:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_40.png)

Enable **Permissive building of fork pull requests**:
![alt text](https://raw.githubusercontent.com/TouK/sputnik-ci/master/wiki-resources/sputnik_45.png)


Finally add [circle.yml](https://raw.githubusercontent.com/TouK/sputnik-test/master/circle.yml) to your project root directory.
