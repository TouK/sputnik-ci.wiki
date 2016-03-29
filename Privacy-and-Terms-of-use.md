## Privacy and security

### Access tokens
We use OAuth2 access tokens to allow users login with their Github account. We do not store access tokens in our database - when user's session expire, they need to log-in again.

Access token is used to fetch list of user's repositories and to add sputnikci user to repository collaborators when user enables Sputnik.ci integration.

### sputnikci user
We created a technical user account [sputnikci](https://github.com/sputnikci) on Github. This user is added to repository collaborator list when Sputnik.ci integration is being enabled on a repository. This user is used to fetch pull request files content, post comments with violations and add pull request build status. We do not use this user to make other changes to your repositories. No human ever reads your code without your permission.

### Abuse protection
Sputnik.ci API does not require any token to communicate from within your CI's build. We used to rely on Travis [encrypted variables](https://docs.travis-ci.com/user/environment-variables/#Encrypted-Variables), but they are not exposed in repository forks, which is a primary use case for Sputnik.ci (see [this discussion](https://github.com/travis-ci/travis-ci/issues/1946) for more details).

Instead we check that Sputnik run was in fact started from your CI's build. Every moder cloud CI exposes a variables representing a build identifier and a REST API to check that this build really exists. We send this identifier to Sputnik.ci and then check that this build is in fact running. We support both Travis CI and Circle CI API.

### Cookies
We use cookies to record current session information and allow users to login to service. We do not use permanent cookies.

## Terms of use
Sputnik.ci is operated by [TouK sp. z o.o. s.k.a](https://touk.pl), a Poland based company.

By using the Sputnik.ci web site ("service") you are agreeing to be bound by the following terms:

* Your use of the Sputnik.ci is at your sole risk. The service is provided on an “as is” and “as available” basis.

* You understand that Sputnik.ci uses third party vendors and hosting partners to provide the necessary hardware, software, networking, storage, and related technology required to run the Service.
