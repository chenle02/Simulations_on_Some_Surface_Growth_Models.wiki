Let's follow the following Git Workflow

# Git Flow: Simplified Version

 1. Main Branch:
        This is your primary branch, also known as main or master.
        It should always contain stable code that is ready for release.
        Only merge into main after thorough testing and review.

2. Development Branch:
        Often called dev or develop, this is where all the development work happens.
        Team members create new branches off dev for specific features or bug fixes.
        Once a feature is complete and tested, it's merged back into dev.

3. Feature Branches:
        Create a branch for each new feature or significant change, branching off from dev.
        Name these branches descriptively, like feature/animation-enhancement or bugfix/rendering-issue.
        These branches are where individual work happens, allowing team members to work on different aspects of the project without interfering with each other.

4. Pull Requests and Code Review:
        When a feature is ready, the developer creates a pull request (PR) to merge it into dev.
        This is an opportunity for code review and feedback from other team members.
        After approval, the PR is merged into dev.

5. Release Branches (Optional):
        If your project has scheduled releases, you can create a release branch off dev.
        This branch is for final testing and minor bug fixes before merging into main.
        After merging into main, it should also be merged back into dev to ensure any fixes are retained.

6. Hotfix Branches (Optional):
        For urgent fixes, create a hotfix branch directly from main.
        Once fixed, merge it back into both main and dev.

# Why This Strategy Works Well:

  * Structure and Organization: It keeps your work organized and ensures everyone is aware of where to branch from and merge into.
  * Parallel Development: Allows multiple features to be developed simultaneously without affecting the stable code.
  * Easy Code Review: Pull requests facilitate easy code reviews and discussions.
  * Flexibility: Can be adapted as per project needs and team size.

## Additional Tips:

  * Consistent Naming Conventions: Agree on a naming convention for branches to keep things clear and organized.
  * Frequent Communication: Regularly discuss who is working on what to avoid conflicts and duplication of work.
  * Regular Merges: Frequently merge dev into feature branches to keep them up-to-date and reduce merge conflicts.
