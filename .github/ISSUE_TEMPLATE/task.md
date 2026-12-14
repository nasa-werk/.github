---
name: Task
about: Create a task (use story or bug report for software)
title:
labels: task
assignees:
---

### Description

[The following section should be cut and pasted into comments when running programs to generate data. Insert Training Data Creation, Training, Inference, or Post-processing before Provenance as appropriate. This paragraph and the Provenance section should then be deleted from the description. For information regarding the data generation process, please refer to the [WERK Data Generation Plan](https://github.com/nasa-werk/werk/blob/main/doc/werk-data-generation.md)].

### Provenance
[Run the following commands and paste the commands and their output into a comment. If the output of `git describe --dirty` has a `-dirty` suffix, stop, and fix the problem first by committing files, stashing files, or moving untracked files elsewhere. Do NOT include any sensitive data in these comments: sanitize the output by replacing your prompt with $, replacing your home directory with $HOME, and replacing your nobackup directory with $nobackup. Do not include the output of the command that produces the data, unless it is a couple of lines long, like when you submit a job to the NAS. Append the time the process took to run in hhh:mm format.]
```
echo WERK_CONFIG=$WERK_CONFIG WERK_DATA=$WERK_DATA
pwd
git describe --dirty
<command>
```
