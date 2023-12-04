Let's follow the following Git Workflow

# Git Flow: Simplified Version

1. Main Branch: This is our primary branch, also known as main. It should always
   contain stable code that is ready for release. Only merge into main after
   thorough testing and review.

   After each push to main, the documentation will be automatically updated to
   reflect the changes:

   https://simulations-on-some-surface-growth-models.readthedocs.io/main


2. Tetris_Domino Branch: This branch is for Mau and Ian to work on the growth
   model with Tetris pieces.

   After each push to main, the documentation will be automatically updated to
   reflect the changes:

   https://simulations-on-some-surface-growth-models.readthedocs.io/tetris_domino/

3. SOS Branch: This branch is for Shehzaib and Seth to work on the
   solid-on-solid model.

4. Pull Requests and Code Review: When a feature is ready, please create a pull
   request (PR) to merge it into main.
   ```
   gh pr create --base main --head <branch-name>
   ```

5. Hotfix Branches (Optional): For urgent fixes, create a hotfix branch directly
   from main. Once fixed, merge it back into main.


6. Before working on the feature branches, you may want to first update it to
   the latest version of main:
   ```
   git checkout <branch-name>
   git pull
   git merge main
   ```

# Why This Strategy Works Well:

  * Structure and Organization: It keeps your work organized and ensures everyone is aware of where to branch from and merge into.
  * Parallel Development: Allows multiple features to be developed simultaneously without affecting the stable code.
  * Easy Code Review: Pull requests facilitate easy code reviews and discussions.
  * Flexibility: Can be adapted as per project needs and team size.

## Additional Tips:

  * Consistent Naming Conventions: Agree on a naming convention for branches to keep things clear and organized.
  * Frequent Communication: Regularly discuss who is working on what to avoid conflicts and duplication of work.
  * Regular Merges: Frequently merge main into feature branches to keep them up-to-date and reduce merge conflicts.
