## Sputnik FAQ

### What is Sputnik?
Sputnik is a handy cloud-based tool which automates code review process.

### Why would I use it in my project?
Sputnik allows to set up code review process using many external checkers like CheckStyle, Scalastyle etc. What is more, Sputnik takes care of configuration and running these tools, so you do not need to configure it manually. In result, your review process is automatic and transparent for project configuration.

### What repositories are supported?
Sputnik currently supports only Git repositories hosted on GitHub. In future it will also work with GitLab.

### How does Sputnik cooperate with CI tools?
In order to provide code reviews Sputnik needs to be called by Travis CI or CircleCI. You need to use one of these tools to build your project.

### How can I use Sputnik?
Process is very simple. Firstly, you just need to sign in to Sputnik using your GitHub account. In next step application will fetch all your repositories. All you need to do is enable it by clicking on big power button and then proceed to first configuration wizard.

### How does review process look from further perspective?
After you configure your project to use Sputnik and integrate it with your CI tools of choice, all you need to do is making a pull request to your repository. Sputnik runs its checkers on code from that pull request and makes review comments to your code. It also works when someone else is submitting pull request to your project.

### Why do I need a pull request to get Sputnik report?
We think that pull request workflow is great and you should use it in your project. However, there are plenty of other reasons:
* **incremental code improvement** - you can use Sputnik to make your code better in small steps, starting right now, making use of [boy scout rule](http://programmer.97things.oreilly.com/wiki/index.php/The_Boy_Scout_Rule)
* **good for legacy codebases** - you don't have to spend a lot of time improving your codebase to make a better "grade" from static analysis tools
* pull request is a great place for discussion 
* this model also supports contributions to your project from other users' forks

### Can Sputnik work without Travis or CircleCI?
At this moment - no. We use these CI tools to build project and run tools on source and compiled files. There is a possibility that in the future Sputnik will be using its own building infrastructure.

### Does Sputnik store any repositories data?
Sputnik does not checkout your repositories. All data that is stored are information about builds and found violations which correspond to comments on pull requests from Sputnik.

### Does Sputnik support private GitHub repositories?
This feature is planned to be implemented in near future. Please contact with us using form on Sputnik page if you need more information about it.

### Why there are repositories on my list which are not mine?
Sputnik fetches information about all repositories that you can access. This means that Sputnik will work not only on your own repositories but also on repositories from organizations you belong to.

### I have created new repository but it is not visible on my repositories list!
Every time you create new repository or you are granted access to someone's repository, you must click on "Sync repos" button in Sputnik. It will force Sputnik to reload fresh information about repositories.
