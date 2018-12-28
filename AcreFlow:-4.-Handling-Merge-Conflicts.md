When merging a feature branch into the master branch, conflicts may arise. These are dealt with on the feature branch by **rebasing**.

When we created our feature branch it was *based* on the master at that time. The master may now have advanced with other commits by other team members. This *rebases* our feature branch on the master as it is now, and applies our changes. **There is potential for conflict here.**  If there are conflicts, they must be resolved, and then rebase completed using the RebaseContinue function: 

