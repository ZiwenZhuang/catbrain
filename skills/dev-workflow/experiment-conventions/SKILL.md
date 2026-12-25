---
name: experiment-conventions
description: Design, configure, launch, and transfer training runs and real-robot deployment experiments. Use when creating or running launch scripts, setting up experiment configs, checking per-run log folder contents (Git records, effective configs, checkpoints, TensorBoard events, ROS bags, provenance), spacing batched launches, syncing .git to training clusters, moving, copying, uploading, or downloading training runs (checkpoints) or deployment log folders, or isolating parallel agents.
---

# Experiment Design and Launching Conventions

## Scope

- Apply these conventions to every experiment, including cluster training and real-robot deployment.
- Give every run its own timestamped log folder containing the evidence needed to reproduce and inspect it.
- Organize every experiment system around three explicit parts: dataset, code, and configuration.

## Experiment Components

### Dataset

- Use publicly available datasets as versioned inputs; datasets are typically immutable.
- Keep source datasets separate from code, configuration, and generated run artifacts.
- Identify the dataset used in the configuration; keep derived data separate from its source.

### Code

- Keep training and deployment pipeline logic in Git-tracked repositories.
- Express pipeline behavior through configuration instead of editing code for each experiment.
- Save relevant repository commit identifiers, Git status, and diffs in the run folder.
- Git status and diffs do not archive untracked file contents; keep experiment logic Git-tracked.
- When syncing code to a training cluster (or other remote run host), explicitly sync the repository's `.git` folder too so commit identifiers, Git status, and diffs are logged properly when training launches (e.g., `train.py`).
  - Partial or subfolder uploads (such as `--upload <name> --subfolder <folder>` in [code-data-sync](../code-data-sync/SKILL.md)) and sync rules that exclude dotfiles omit `.git`; sync it separately when using those.
  - In a Git worktree, `.git` is a pointer file to the local main repository's gitdir and will not resolve on the remote host; keep the remote copy as a standalone Git checkout (not just that pointer file). Verify `git status` succeeds on the cluster before launching.

### Configuration

- Always define configuration through reusable, Git-tracked templates with explicit parameters.
- Let configuration select pipeline behavior, including data, model, optimizer, environment, and deployment settings.
- Save the effective configuration content, including overrides needed to recover the run settings.
- For deployment, include runtime settings and the policy configuration used by the robot.
- Record which existing model or training run is used when resuming or deploying.

## Per-Run Log Folder (aka. Data)

- Create a separate timestamped folder for each experiment run, with an optional descriptive run name.
- Keep the run's Git records, configuration, and applicable outputs together; avoid reusing earlier run folders.
- Follow the project's existing naming and file layout rather than requiring identical folder names across projects.

### Required Contents

| Artifact | Training run | Real-robot deployment run |
| --- | --- | --- |
| Git records | Commit, status, and diffs, such as `git/*.diff` | Commit, branch, status, and diff, such as `git_status_*.txt` |
| Configuration | Effective environment and agent settings, such as `params/*.yaml` | Deployment settings, policy configuration, and training-product provenance |
| Run outputs | Model checkpoints and TensorBoard events | ROS bags containing joint-state data recoverable offline, optional odometry with its extrinsic to a robot link, and other available trajectory and monitoring data |

ROS bags can serve both trajectory recording and monitoring; a separate trajectory
export or curve file is not required. A deployment can reference an existing model
artifact without copying the model into every run folder.

## Launching Runs

- **Before running a launch script, confirm it creates a new timestamped run folder and writes all [Required Contents](#required-contents)** (Git records, effective config with overrides, and model checkpoints and TensorBoard events for training, or provenance and ROS bags for deployment); fix any gaps before launching.
- **Launch batched experiment variants one at a time, at least 2 seconds apart.** Most timestamps only reach second-level precision, so two launches started in the same second receive the same run name and resolve to the same run folder; the later launch then writes into the earlier run's folder and mixes two runs' records.
- Confirm that a launch created its own new run folder, and that it is the one you expect, before starting the next launch.
- Do not work around a colliding timestamp by reusing or merging a folder; a variant needs its own folder.

## Training Recording

- Save checkpoint snapshots at configured intervals and at normal completion.
- Use the runner's checkpoint format for model and supported training state.
- Save training curves through TensorBoard events or the project's equivalent logger.

## Deployability of a Training Run

- A training run must be deployable on the real robot with the deployment code, and at most one step once that code and its environment are in place on the machine.
- "One step" means a deployment entry script that is handed the training run folder or its checkpoint and loads the policy from it directly. Exporting, converting, registering, or copying the model must not be a separate manual step; if the deployment needs a derived artifact, the deployment must produce it.
- Deployability must not require code changes for each training run. Anything that differs between training runs belongs in configuration, which includes the model, environment, action space, observation and control settings, and the deployment runtime settings. This is the separate "Code" and "Configuration" distinction from the Experiment Components section: a run that spans several checkpoints, several robots, or a different observation set is still reached through configuration, not through edits.
- If making a training run deployable needs a design change, such as a new interface or artifact format, stop and ask the user to design it. A small fix that fits existing patterns is allowed; report it, and do not paper over the gap by hand-editing artifacts for the run.

## Robot Deployment Recording

- Deployment typically consumes a training product; log the exact product actually loaded for each policy.
- Record its artifact identifier or path and its source training run and checkpoint iteration, for example `20261020_113000_walk/model_2000.pt`.
- For exported products such as ONNX models, preserve the link from the exported artifact to that training run and checkpoint.
- Save this provenance in the deployment run folder, for example in `deployment_info.yaml`; a mutable alias such as `latest` alone is insufficient.
- Record available robot trajectory data through the deployment's configured ROS topics.
- Always record joint-state data, in whatever topics and message types the robot provides, such that the actual robot joint states can be reconstructed offline.
  - Raw or robot-specific data, such as motor-level states, is acceptable; record it rather than converting it at runtime.
  - Save what the offline conversion needs alongside the bag, such as joint order and naming, motor-to-joint mapping, offsets, directions, and gear ratios, when they are not already in the recorded messages.
- Odometry is optional, since the robot may not have a reliable estimate. When it is recorded, also record the extrinsic transform from the frame the odometry tracks, such as a camera, lidar, IMU, or motion-capture marker frame, to a robot link in the URDF, as a static transform or in the run's metadata. Without that extrinsic the odometry cannot be connected to the robot model.
- Also include commands, feedback, and available sensor/debug topics relevant to the experiment.
- After a run, check with `ros2 bag info` that the joint-state data, and any odometry data, are present with nonzero message counts, and that recorded odometry has its extrinsic in the bag or run metadata.
- Keep the bag data and its metadata in the run folder.

## Moving or Transferring Run Folders

- **Treat each per-run folder as the unit of transfer—never move, copy, upload, or download single files out of it.** Whenever a training run (checkpoints) or a deployment log is moved or copied anywhere (between cluster, workstation, robot, or local storage/archives), preserve the run folder's directory structure and [Required Contents](#required-contents) together.
- **Training run folders:** Never move or copy a standalone checkpoint file (`model_<iteration>.pt`) by itself. To save disk space, you may omit intermediate checkpoints and keep only the last checkpoint file, **but always include the rest of the run folder**:
  - Configuration files (such as `params/*.yaml`)
  - Training curve / TensorBoard event files (such as `events.out.tfevents.*`)
  - Git logging files (such as `git/*.diff`, commit, and status records)
- **Deployment log folders:** Always move or copy the full deployment run folder (such as `<timestamp>_<run_name>/`), keeping Git records (such as `git_status_*.txt`), deployment configuration and provenance (such as `deployment_info.yaml` and `policy_configs/`), and the complete `rosbag/` directory and metadata together rather than moving or copying individual bag or metadata files.
- Prefer folder-level operations (such as [code-data-sync](../code-data-sync/SKILL.md), `rsync`, or directory-level `cp -r` / `mv`) over single-file transfers.

## Parallel Agents in Isolated Environments

- Give each agent its own Git worktree or clone and branch; never let parallel agents edit one checkout.
- Isolate runtime environments and Python packages per agent as described in the core coding principles (one Docker image, one container per worktree); fall back to a per-worktree venv when Docker is impractical.
- Keep configuration changes inside the agent's own checkout; do not edit shared configuration in place.
- Datasets and per-run log folders may be shared across agents:
  - Mount `~/Datasets` read-only; write derived data elsewhere.
  - Include the agent or worktree name in run names, since parallel launches can share a timestamp; regardless of the name, still space launches at least 2 seconds apart (see [Launching Runs](#launching-runs)).
- In containers, mount `~/Data`, `~/Datasets`, and the main repository's `.git` at their host paths so symlinks and worktree Git records resolve.
- Keep dependencies in the image and code in the mount. If a worktree changes dependencies, rebuild the image or install into that container only; do not install into the shared image from a worktree.

## Example Layout

The checked `instinctlab` training entrypoint and `instinct_rl` runner produce:

```text
<log_dir>/
  git/*.diff
  params/env.yaml
  params/agent.yaml
  model_<iteration>.pt
  events.out.tfevents.*
```

The checked `instinct_onboard` deployment scripts use this layout when logging is enabled:

```text
deployment_logs/<timestamp>_<run_name>/
  git_status_*.txt
  deployment_info.yaml
  rosbag/
```

Some deployment scripts additionally archive policy YAML files under `policy_configs/` and
records model/motion file fingerprints without copying those assets. Simpler
deployment scripts record selected settings and a source log path; that alone
does not guarantee fully recoverable configuration content.

These layouts illustrate existing behavior. Some deployment scripts allow logging
to be disabled, and their timestamp helper can reuse a folder for the same name
within one minute. Neither behavior satisfies the per-experiment-folder convention;
the reuse case is what the spacing rule in [Launching Runs](#launching-runs) prevents.
Do not assume complete source archives, dependency manifests, console capture,
random-number-state recovery, or recording of every possible ROS topic.
