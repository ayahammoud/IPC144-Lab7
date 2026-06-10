## Exersice 1:

1. The conflict accurred because I was merging two branches togther with two files that have slightly diffrent lines.

the programming, the GIT line, Database and Web Development lines.

2. If the latest changes had been merged or pulled more often before editing editing further, Git would have had an easier time combining the work.

3.  To avoid conflicts when working on multiple devices:
- Push changes frequently to the remote repository.
- Pull the latest changes before starting work on another device.
- Commit changes often with meaningful commit messages.
- Work on separate branches for different features.
- Merge changes regularly instead of waiting until many changes accumulate.

4. The most challenging part was determining how to combine the changes from both branches without losing any important information.

5. Git inserted conflict markers directly into the file:

<<<<<<< HEAD
...
=======
...
>>>>>>> desktop-updates

## Exersice 2:

1. I had to check the temperature approximately 3 times before Git identified the first bad commit. Each time, I viewed the recipe file and marked the commit as either good or bad

2. Git would find the bug in roughly 7 steps

3. Git bisect is much more efficient than manually checking every commit. With manual checking, I would need to inspect commits one by one until I found the bug.
4. Git bisect is most useful when a bug appears and it is unclear which commit introduced it

5. To start a bisect session, I need:
- A current commit that is known to be bad (contains the bug).
- An older commit that is known to be good (does not contain the bug).

