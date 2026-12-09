---
name: Task
about: Create a task (use story or bug report for software)
title:
labels: task
assignees:
---

### Description

[The following section should be cut and pasted into comments when running programs to generate data. This comment and the Provenance section should then be deleted from the description.]

### Provenance
[Run the following commands and paste the commands and their output into a comment. If the output of `git describe --dirty` has a `-dirty` suffix, stop, and fix the problem first by committing files, stashing files, or moving untracked files elsewhere. Do not include the output of the command that produces the data, unless it is a couple of lines long, like when you submit a job to the NAS. Sanitize paths, groups, and other sensitive items. Append the time the process took to run in hhh:mm format.]
```
echo WERK_CONFIG=$WERK_CONFIG WERK_DATA=$WERK_DATA
pwd
git describe --dirty
<command>
```
