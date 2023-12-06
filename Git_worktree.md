# Work flow using git worktree:

1. Create a bare branch:
    ``` shell
    git clone --bare git@github.com:chenle02/Simulations_on_Some_Surface_Growth_Models.git Simulation_Worktree
    ```
    The output and the folders look like this:
    ``` shell
    ❯ git clone --bare git@github.com:chenle02/Simulations_on_Some_Surface_Growth_Models.git Simulation_Worktree
    Cloning into bare repository 'Simulation_Worktree'...
    remote: Enumerating objects: 867, done.
    remote: Counting objects: 100% (120/120), done.
    remote: Compressing objects: 100% (41/41), done.
    remote: Total 867 (delta 90), reused 91 (delta 79), pack-reused 747
    Receiving objects: 100% (867/867), 15.78 MiB | 748.00 KiB/s, done.
    Resolving deltas: 100% (500/500), done.

    ~ 23s
    ❯ cd Simulation_Worktree

    ~/Simulation_Worktree main
    ❯ tree -L 2
    .
    ├── branches
    ├── config
    ├── description
    ├── HEAD
    ├── hooks
    │   ├── applypatch-msg.sample
    │   ├── commit-msg.sample
    │   ├── fsmonitor-watchman.sample
    │   ├── post-update.sample
    │   ├── pre-applypatch.sample
    │   ├── pre-commit.sample
    │   ├── pre-merge-commit.sample
    │   ├── prepare-commit-msg.sample
    │   ├── pre-push.sample
    │   ├── pre-rebase.sample
    │   ├── pre-receive.sample
    │   ├── push-to-checkout.sample
    │   └── update.sample
    ├── info
    │   └── exclude
    ├── objects
    │   ├── info
    │   └── pack
    ├── packed-refs
    └── refs
        ├── heads
        └── tags

    9 directories, 18 files
    ```

 2. Add the main branch to the bare branch in the folder branches:
    ``` shell
    ~/Simulation_Worktree main
    ❯ git worktree add branches/main main
    Preparing worktree (checking out 'main')
    HEAD is now at 59e4c77 Create CODE_OF_CONDUCT.md

    ~/Simulation_Worktree main
    ❯ tree -L 2
    .
    ├── branches
    │   └── main
    ├── config
    ├── description
    ├── HEAD
    ├── hooks
    │   ├── applypatch-msg.sample
    │   ├── commit-msg.sample
    │   ├── fsmonitor-watchman.sample
    │   ├── post-update.sample
    │   ├── pre-applypatch.sample
    │   ├── pre-commit.sample
    │   ├── pre-merge-commit.sample
    │   ├── prepare-commit-msg.sample
    │   ├── pre-push.sample
    │   ├── pre-rebase.sample
    │   ├── pre-receive.sample
    │   ├── push-to-checkout.sample
    │   └── update.sample
    ├── info
    │   └── exclude
    ├── objects
    │   ├── info
    │   └── pack
    ├── packed-refs
    ├── refs
    │   ├── heads
    │   └── tags
    └── worktrees
        └── main

    12 directories, 18 files
   ```
2. Add the Tetris_Domino branch in the folder branches:
   ``` shell
    ~/Simulation_Worktree main
    ❯ git worktree add branches/Tetris_Domino Tetris_Domino
    Preparing worktree (checking out 'Tetris_Domino')
    HEAD is now at ba8379b succesful ballistic tests for the square on the boundaries

    ~/Simulation_Worktree main
    ❯ tree -L 2
    .
    ├── branches
    │   ├── main
    │   └── Tetris_Domino
    ├── config
    ├── description
    ├── HEAD
    ├── hooks
    │   ├── applypatch-msg.sample
    │   ├── commit-msg.sample
    │   ├── fsmonitor-watchman.sample
    │   ├── post-update.sample
    │   ├── pre-applypatch.sample
    │   ├── pre-commit.sample
    │   ├── pre-merge-commit.sample
    │   ├── prepare-commit-msg.sample
    │   ├── pre-push.sample
    │   ├── pre-rebase.sample
    │   ├── pre-receive.sample
    │   ├── push-to-checkout.sample
    │   └── update.sample
    ├── info
    │   └── exclude
    ├── objects
    │   ├── info
    │   └── pack
    ├── packed-refs
    ├── refs
    │   ├── heads
    │   └── tags
    └── worktrees
        ├── main
        └── Tetris_Domino

    14 directories, 18 files
    ```

3. Add the SOS_Working branch to the folder branches:
   ``` shell
    ~/Simulation_Worktree main
    ❯ git worktree add branches/SOS_Working SOS_Working
    Preparing worktree (checking out 'SOS_Working')
    HEAD is now at efa372b Add all changes in the history

    ~/Simulation_Worktree main
    ❯ tree -L 2
    .
    ├── branches
    │   ├── main
    │   ├── SOS_Working
    │   └── Tetris_Domino
    ├── config
    ├── description
    ├── HEAD
    ├── hooks
    │   ├── applypatch-msg.sample
    │   ├── commit-msg.sample
    │   ├── fsmonitor-watchman.sample
    │   ├── post-update.sample
    │   ├── pre-applypatch.sample
    │   ├── pre-commit.sample
    │   ├── pre-merge-commit.sample
    │   ├── prepare-commit-msg.sample
    │   ├── pre-push.sample
    │   ├── pre-rebase.sample
    │   ├── pre-receive.sample
    │   ├── push-to-checkout.sample
    │   └── update.sample
    ├── info
    │   └── exclude
    ├── objects
    │   ├── info
    │   └── pack
    ├── packed-refs
    ├── refs
    │   ├── heads
    │   └── tags
    └── worktrees
        ├── main
        ├── SOS_Working
        └── Tetris_Domino

    16 directories, 18 files
    ```

4. Now you can work on multiple branches at the same time:
    ```shell
    ~/Simulation_Worktree main
    ❯ cd branches/main

    ~/Simulation_Worktree/branches/main main
    ❯ git branch
    + SOS_Working
    + Tetris_Domino
    * main

    ~/Simulation_Worktree/branches/main main
    ❯ cd ../Tetris_Domino

    ~/Simulation_Worktree/branches/Tetris_Domino Tetris_Domino
    ❯ git branch
    + SOS_Working
    * Tetris_Domino
    + main

    ~/Simulation_Worktree/branches/Tetris_Domino Tetris_Domino
    ❯ cd ../SOS_Working

    ~/Simulation_Worktree/branches/SOS_Working SOS_Working
    ❯ git branch
    * SOS_Working
    + Tetris_Domino
    + main
    ```
