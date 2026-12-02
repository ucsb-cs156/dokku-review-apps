## Architecture
A request in the completed project will look something like this:
<img width="1299" height="621" alt="image" src="https://github.com/user-attachments/assets/0760ebae-46d2-42ca-bd55-50a64a26e479" />

As a short breakdown, here's a summary of the responsibility of all of the pieces.

## GitHub Actions
GitHub Actions is the orchestrator. It starts the whole process, manages it, dispatches things that are needed to be done, and updates the deployment status on GitHub.

It starts by building the Docker image of the project, and saving it to GHCR, Github's Container Repository. After that, (as yet to be completed), it will request a set of credentials from KeyCloak Self-Service Portal, who will provide a Client ID and Client Secret.

It will then provide these values, along with the app that should be cloned, to Dokku via OpkSSH. It will also give the Review App a name. After this is completed successfully, it will report a successful GitHub deployment.


GitHub Actions will also handle app-specific requirements, such as registering with the Webhook redistributor for Frontiers.

## Dokku
These dokku scripts are designed to be as "smart" as possible while requiring minimal inputs and minimal changes. The scripts are provided a Template App, which is the dokku application that will be cloned to create a review app. The scripts will automatically
detect attached Redis, Mongo, and Postgres instances, and clone a copy of each datastore for a review app. After that, it will update the review app to use the pull request's branch, start the app, and enable HTTPS. To take care of most configuration, the environmental variables from the template app are cloned, which handles the majority of cases.
