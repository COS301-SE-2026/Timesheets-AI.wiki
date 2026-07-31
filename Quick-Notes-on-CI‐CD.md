CI/CD is an automated workflow that helps developers build, test and deploy software consistently. Instead of manually compiling code, running tests and deploying applications, the pipeline performs these tasks automatically whenever code is pushed to the repository - for us: this occur when there is a push or a pull request is created to these branches: main or dev. This reduces human error and speeds up development . 

The term **CI/CD** consists of two related practices:
- **Continuous Integration (CI)** - Developers frequently merge their code changes into a shared repository. Every change triggers an automated process that builds application, checks code quality and runs tests to detect bugs and issues earlier. 
- **Continuous Delivery/Development (CD)** - Once the application has successfully passed all CI checks, it is packaged into an artifact and either made ready for deployment (Continuous Delivery) or automatically deployed to an environment (Continuous Deployment). 
## How does continuous delivery work?

A continuous delivery pipeline could have a manual gate right before production. (*this is what I WANT to implement*). A gate requires human intervention. 

## Benefits of CI/CD tools

1. **Faster development cycles**
	Automating repetitive and time-consuming tasks enable development teams to push out changes faster and more frequently.

2. **Improved code quality**
	Automated tests help with faster release of features and manual testing can be repetitive and time-consuming. Automated testing helps discover bugs and errors earlier. 
	
3. **Reduced manual intervention**
   Helps to reduce human errors and repetitive tasks. Each step becomes repeatable, more efficient and consistent. 