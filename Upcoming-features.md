Following are some notes on possible features to be built out at some point.

## Google login

Allow people to log in with their Google accounts.
* Add a boolean field on users to capture whether a person has fully registered their account.
* Move the GitHub-specific fields on the users table into a separate relation.
* Add a new table to hold Google-specific fields.
* Add a "Log in with Google" button to the sign-in page.
* There will be a two-step workflow.
** After clicking on the login button, the user is presented with the Google permissions page and accepts the permissions.  If everything works, the user is then redirected back to Digraph.  If the user has not signed in before, or they have not completed account registration before, they will be presented with a form that asks for the repo name to be used.
** The potential repo name provided by the user during this second step is cross-checked with GitHub repos and considered invalid if a GitHub repo with the same name exists.  The input field forces the user to choose a GitHub-like repo name by disallowing certain letters and combinations of letters.
* Once the new user has chosen a valid repo name, account registration will be marked as complete, and the next time the user logs in, they will go straight to the landing page.

The cross-check against GitHub is needed to prevent issues from arising when a GitHub user with the same account name later attempts to log in. Things should just work for GitHub users without their having to select a different login name.