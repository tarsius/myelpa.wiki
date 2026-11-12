# MyELPA — Curate your very own ELPA

MyELPA allows anyone to easily and quickly publish their own ELPA.

MyELPA uses [Package-Build](https://github.com/melpa/package-build), which is
also used by [MELPA](https://melpa.org), but the surrounding tooling is much
simpler in the case of MyELPA.  Package-Build and MyELPA are maintained by the
same person.

# Common initial steps

Fork this repository on your preferred forge at
https://codeberg.org/tarsius/myelpa/ or at https://github.com/tarsius/myelpa/.
Consider using a name other than "myelpa", you can also change this later.

Add some package recipes and probably remove `recipes/package-build`.
The recipe format is described at https://github.com/melpa/melpa#recipe-format.

You can build locally using the following commands, but have to install docker
before doing so.

```sh
make container-image  # build the docker image
make container-build  # build the packages
```

For more make targets, see `make help`.

# Getting started on Codeberg

1. Enable Forgejo Actions

   - Go to "Settings > Units > Overview"
   - Select "Enable integrated CI/CD pipelines with Forgejo Actions"
   - Click "Save settings"

2. Enable Forgejo Pages

   - Nothing to do here

3. Update hardcoded URLs in `.forgejo/workflows/build.yaml`

   Unfortunately a few URLs have to be hardcoded in this file.  The variables,
   which would allow us to skip this step, are unfortunately unset for scheduled
   action runs.  To find all the URLs that need to be changed, search for
   "codeberg".

# Getting started on Github

1. Enable Github Actions

   - Go to "Settings > Actions > General"
   - Select "Allow username, and select non-username, actions and reusable workflows"
   - Unselect "Allow actions created by GitHub"
   - Unselect "Allow actions by Marketplace verified creators"
   - Paste into "Allow or block specified actions and reusable workflows"
     ```
     actions/cache@*,
     actions/checkout@*,
     actions/deploy-pages@*,
     actions/upload-artifact@*,
     actions/upload-pages-artifact@*,
     melpa/package-build@*,
     ```
   - Click "Save"

2. Enable Github Pages

   - Go to "Settings > Pages"
   - Select "Github Actions" as "Source"
   - Select "Enforce HTTPS"
   
   Disregard the bogus error message "Actions is currently unavailable for your
   repository, and your Pages site requires a Jekyll build step. [...]"  You
   just enabled actions and we intentionally do not use Jekyll.
     
# Personalize your ELPA

Now that you have added some recipes and the forge-specific bits have been
configured, you can push your recipes to your fork.  Wait a bit to see if
the action run succeeds.

(Note that on the very first Github Actions run, some URL variables seem
to be unset, resulting in invalid instructions in the generated webpage.
That can be fixed by triggering the action manually.)

Next you should further personalize your fork to really make it YourELPA.

1. If you haven't done so yet, use a name other than "myelpa".
2. In the repository sidebar, add a link to the ELPA webpage.
3. Describe YourELPA in `README.org`.  Please keep a link to this wiki intact.
4. Describe YourELPA in `index.html`.  Please keep a link to this wiki intact.
5. Increase the build frequency in `.{forgejo|github}/workflows/build.yaml`,
   but don't be wasteful.  See `schedule` [documentation]( https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule).
   Note that `workflow_dispatch` is used as an additional workflow trigger,
   meaning that you can click on a button in the web interface to trigger
   an unscheduled build.
