# Setting Up Review Apps
Setting up review apps on a conventional CS156 project is not terribly difficult. There are a couple of things you need to consider.

### 1. Consider Externalities
Does the application depend on an external source for data? Does it sync with it? Can we enroll it in the application programmatically? Would the keys set on a template application also be valid if copied to another application (Think a UCSB API Key, or a webhook secret, which both must initially be set, but for whom do not need to be enrolled).

If an environmental variable needs to be copied, the scripts will take care of it with no issue.

### 2. Consider startup behavior
ECI is concerned about how many applications are created and running during this process, and would like us to conserve our CPU usage. Does the application run a sync on startup?

### 3. Swap Google OAuth for Keycloak.
This isn't too bad at all. In general, there are four changes: Setting up a QA profile to run KeyCloak on, setting up Keycloak as an OIDC provider, and exempting the new files from coverage.
A great, simple example is [here](https://github.com/ucsb-cs156/proj-dining/pull/185/changes#diff-7689839c58ac94db4ad856cbcac28b21840e49942107befebc0ca8e08aff0904).

### 4. Add the Review Apps Workflow.
As long as the application is Dockerized, with a Dockerfile at the source root, this is usually pretty simple. You can copy the 3 files listed [here](https://github.com/ucsb-cs156/proj-dining/pull/184/changes#diff-94cb543aa91c622965112c02a6b059ef055cdef927b34a1af2d7020cfb9409d9).
46 creates an image based on the main branch, and a cache for the branches to work off of. 47 removes a review app when a PR is merged or closed. 48 creates a review app upon the opening of a PR (if the opener has write access).

However, if an application requires new or separate credentials that need to be enrolled separately, this can be difficult. You'll need to modify [handle_deploy_action](https://github.com/ucsb-cs156/dokku-review-apps/blob/main/handle_deploy_actions_dokku.sh) and [deploy_postgres_app](https://github.com/ucsb-cs156/dokku-review-apps/blob/main/deploy_postgres_app.sh)
to support an additional parameter.
