# Conner’s Obsidian preferences

Follow the repository’s `AGENTS.md` as well as these personal preferences.

# Git push authorization

Normal, non-force pushes to the current feature or PR branch are
preauthorized when needed to complete my requested work, including
PR babysitting and CI fixes. Do not ask for separate confirmation.
Run relevant validation and keep Git hooks enabled.

For `conner-vanta/dotfiles`, land requested changes with a normal
fast-forward push to `main` after the required GitHub check passes on
the same commit. Use a branch to run the check and skip pull request creation.

# Authentication / Authorization Issues

If you run into any authentication / authorization issues with GitHub, Datadog, or any other service, then load the Ona shell exports and then try again. Usually this means an environment variables isn't set. Loading the shell exports will set the environment variables.

# Pull request labels

Do not add the `requires-human-review` label to any pull request.

# Pull request coverage comments

When linking to retained coverage in an inline comment on a removed test, use
the exact name of each retained test as the text of its GitHub permalink.
