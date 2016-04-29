Sputnik.ci is operated by TouK sp. z o.o. s.k.a („TouK”), a Poland based company.

By using the Sputnik.ci web site (“Service”) and any services offered via Sputnik.ci you are agreeing to be bound by the following terms and conditions (“Terms of Service”).
TouK sp. z o.o. s.k.a may modify in any time and without notice these terms or any additional terms that apply to the Sputnik.ci. You should look at the terms regularly. Continued use of the Service after any such changes shall constitute your consent to such changes. If You do not agree to the modified terms for the Sputnik.ci, You should discontinue Your use of the services. 
Violation of any of the terms below will result in the blocking You the possibility of using sputnik.ci. While TouK prohibits such conduct and Content on the Service, you understand and agree that TouK cannot be responsible for the Content posted on the Service and you nonetheless may be exposed to such materials. You agree to use the Service at your own risk.

### Account Terms
* You must be 13 years or older to use this Service.
* You must be a human. Using the Services by “bots” or other automated methods are not permitted.
* You are responsible for maintaining the security of your account. TouK cannot and will not be liable for any loss or damage from your failure to comply with this security obligation.
* You may not use the Service for any illegal or unauthorized purpose. You must not, in the use of the Service, violate any laws in your jurisdiction (including but not limited to copyright laws).

### Access tokens
We use OAuth2 access tokens to allow users login with their Github account. We do not store access tokens in our database - when user's session expire, they need to log-in again.

Access token is used to fetch list of user's repositories and to add Sputnik.ci user to repository collaborators when user enables Sputnik.ci integration.

### Sputnik.ci user
We created a technical user account [sputnikci](https://github.com/sputnikci) on Github. This user is added to repository collaborator list when Sputnik.ci integration is being enabled on a repository. This user is used to fetch pull request files content, post comments with violations and add pull request build status. We do not use this user to make other changes to your repositories. No human ever reads your code without your permission.

### Abuse protection
Sputnik.ci API does not require any token to communicate from within your CI's build. We used to rely on Travis [encrypted variables](https://docs.travis-ci.com/user/environment-variables/#Encrypted-Variables), but they are not exposed in repository forks, which is a primary use case for Sputnik.ci (see [this discussion](https://github.com/travis-ci/travis-ci/issues/1946) for more details).

Instead we check that Sputnik run was in fact started from your CI's build. Every moder cloud CI exposes a variables representing a build identifier and a REST API to check that this build really exists. We send this identifier to Sputnik.ci and then check that this build is in fact running. We support both Travis CI and Circle CI API.

### Cookies
We use cookies to record current session information and allow users to login to service. We do not use permanent cookies.

### Fees, Prices
The Service is provided free of charge only in relation to public repositories. Private repositories are free of charge only during the trial period appointed by TouK. After the trial period TouK will charge You for private repositories according to TouK’s price list posted on the Service site.
Prices, fees of all Services and payment policies for the Service, are subject to change upon 30 days notice from us. Such notice may be provided at any time by posting the changes to the Service site.

### General Conditions
* Your use of the Sputnik.ci is at your sole risk. The service is provided on an “as is” and “as available” basis.
* You understand that Sputnik.ci uses third party vendors and hosting partners to provide the necessary hardware, software, networking, storage, and related technology required to run the Service.
* TouK shall not be liable to You or to any third-party for any modification, price change, suspension or discontinuance of the Service.
* TouK claim no intellectual property rights over the material You provide to the Service.
* You may not duplicate, copy, or reuse any portion of the HTML/CSS, Javascript, or visual design elements or concepts without express written permission from TouK. You may not use the Sputnik.ci name with express written permission from TouK.
* You agree not to reproduce, duplicate, copy, sell, resell or exploit any portion of the Service, use of the Service, or access to the Service without the express written permission by TouK.
* You must not modify, adapt or hack the Service or modify another website so as to falsely imply that it is associated with the Service, TouK, or any other TouK service.
* Verbal, physical, written or other abuse (including threats of abuse or retribution) of any TouK customer, employee, member, or officer will result in immediate blocking the Service for You.
* You must not transmit any worms or viruses or any code of a destructive nature.
* TouK does not warrant that (i) the service will meet your specific requirements, (ii) the service will be uninterrupted, timely, secure, or error-free, (iii) the results that may be obtained from the use of the service will be accurate or reliable, (iv) the quality of any products, services, information, or other material purchased or obtained by You through the service will meet your expectations, and (v) any errors in the Service will be corrected.
* You expressly understand and agree that TouK shall not be liable for any direct, indirect, incidental, special, consequential or exemplary damages, including but not limited to, damages for loss of profits, goodwill, use, data or other intangible losses (even if TouK has been advised of the possibility of such damages), resulting from: (i) the use or the inability to use the service; (ii) the cost of procurement of substitute goods and services resulting from any goods, data, information or services purchased or obtained or messages received or transactions entered into through or from the service; (iii) unauthorized access to or alteration of your transmissions or data; (iv) statements or conduct of any third party on the service; (v) or any other matter relating to the service.
* The failure of TouK to exercise or enforce any right or provision of the Terms of Service shall not constitute a waiver of such right or provision. 

### Questions
Any questions about the Terms of Service should be addressed to sputnik@touk.pl.
