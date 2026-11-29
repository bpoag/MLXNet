# MLXNet 0.41.13 (experimental)

**Distributed, fully local LLM inference for Apple Silicon Macs.**

MLXNet is a native macOS application that brings multiple Apple Silicon Macs together to share the memory and processing required to run compatible large language models. One Mac coordinates the cluster; the others participate in distributed model execution. Prompts and inference run on your machines rather than through a hosted inference service.

> **Important — shared model storage is required.** Before initializing a cluster, mount a network share containing your model files **on every participating Mac**, including the coordinator. The share must be accessible and readable by the macOS account running MLXNet on **each** node. MLXNet must be able to verify the model directory from all nodes. A share that is mounted only on the coordinator is not sufficient.

## Requirements

- Two or more Apple Silicon Macs (M-series) for a multi-node cluster; one Mac can be used for initial setup and exploration.
- macOS and a compatible build of MLXNet installed on each participating Mac.
- A working local network between the Macs. A wired Ethernet connection is recommended for distributed inference.
- A network-accessible model repository, such as an SMB share, mounted and readable on every participating Mac.
- Enough combined memory for your selected model, with some overhead for macOS, inference buffers, and context.
- **To build from source:** a current, full installation of Xcode on an Apple Silicon Mac. The included build script requires macOS on arm64.

MLXNet's app and node listeners need permission to communicate over the local network. If macOS prompts for Local Network access, allow it. Firewall settings must permit communication among participating Macs.

## Quick start

### 1. Install and open MLXNet on every Mac

If you already have a built `MLXNet.app`, copy it to each participating Mac and launch it normally.

To build from source:

1. Extract the source archive on an Apple Silicon Mac.
2. Open `MLXNet.xcodeproj` in Xcode.
3. Select the **MLXNet** scheme and the **My Mac** destination.
4. Press **Command-R** to build and launch the GUI.

Alternatively, double-click **Build MLXNet.command** in the project folder. On success, the build script publishes `MLXNet.app` to your Desktop; copy that app to other Macs via Finder or AirDrop. The script builds on an Apple Silicon Mac and expects full Xcode.

Leave MLXNet open on all Macs you intend to join.

### 2. Mount the shared model repository on *every* node

The model storage location should be on a network share accessible to all machines, not a local-only folder on the coordinator.

For an SMB share on macOS:

1. In Finder, choose **Go > Connect to Server** (**Command-K**).
2. Enter the share address, for example `smb://nas.example.local/Models`.
3. Authenticate and mount the share.
4. Repeat these steps on **every** participating Mac, using an account that has permission to read the model files.
5. Verify that the share appears in Finder and that you can open the model directory on every Mac.

For example, you might use:

```text
/Volumes/Media/Models/MLXNet
```

Prefer the **same mounted path** on every Mac. Be aware that macOS may silently rename a mount to `/Volumes/Media-1` when `/Volumes/Media` is already occupied; a path that looks correct on one Mac may be wrong on another.

**Do not continue until the share is mounted, accessible, and verified from every node.** If the share disconnects after setup, reconnect it before loading or running the model. Keep access to the share available for the duration of the session.

### 3. Form the cluster — **1. Cluster**

Choose one Mac as the **coordinator**. This is the Mac on which you will choose the model, initialize the distributed deployment, and chat.

1. Open MLXNet on the coordinator and on each worker Mac.
2. On the coordinator, open **1. Cluster**.
3. Locate the other MLXNet instances on the network. The interface uses an eight-hex-digit identity, displayed as `CCCC-NNNN`, for each node.
4. Add each desired peer using its identity shown in the peer's MLXNet window. When prompted, enter the identity of the **Mac being added**, not the coordinator's identity.
5. Alternatively, from a worker Mac choose **Join Existing Cluster…**, enter the coordinator hostname and the **coordinator's** displayed identity, then select **Join Cluster**.
6. Use **Refresh** and **Test Cluster** on the coordinator to confirm that the nodes can communicate.

An authenticated, responsive peer should show green for joined/ready status. This indicates cluster membership, **not** that a model has finished loading. Yellow indicates partial availability; black/clear indicates disconnection; red indicates an error. Blue is used for sending or receiving stage data.

### 4. Verify storage — **2. Storage**

1. On the coordinator, select **Next** to open **2. Storage**.
2. Enter or browse to the mounted model repository, such as `/Volumes/Media/Models/MLXNet`.
3. Select **Verify Again** to check access to the repository across the cluster.
4. Resolve any inaccessible paths, permissions, missing mounts, or offline nodes, and run verification again.
5. Continue only when storage verification succeeds for all participating nodes.

The model repository is shared, but each node still must have a valid filesystem path to the model files. Do not assume the coordinator's successful mount proves access from other Macs.

### 5. Select a model — **3. Model**

1. Navigate to **3. Model**.
2. Choose a compatible model from the available selections.
3. Confirm that the corresponding files are present in the configured repository, or use the application's supported model-acquisition workflow where available.
4. Ensure there is enough aggregate memory for the model and its execution overhead. Larger models and longer contexts require additional overhead.
5. Select **Next**.

Model compatibility depends on the architecture and file format supported by the particular MLXNet release; not every model on Hugging Face is necessarily runnable as a distributed model.

### 6. Initialize — **4. Initialize**

1. Review the displayed node count, model selection, and storage path.
2. Select **Go**.
3. MLXNet verifies the model, assigns or prepares model layers for the nodes, and loads the distributed execution stages.
4. Follow the initialization progress and the individual node status cards. Wait until MLXNet reports that inference is ready.

If initialization fails, first inspect the node status and storage checks. The most common setup issues are an unreachable node, a disconnected share, or an incorrect model path.

### 7. Chat — **5. Chat**

1. Open **5. Chat** once initialization succeeds.
2. Enter a prompt and submit it.
3. Watch the per-node activity cards: they show network transfers and stages of distributed execution, allowing you to see which node is active.

Distributed inference is principally useful for running larger models across the combined memory of several Macs; it will not necessarily improve token throughput over a single high-performance machine.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| A node does not appear | Confirm MLXNet is open on that Mac, both machines are reachable, Local Network permission is granted, and firewall rules allow peer communication. Use **Refresh**. |
| A node joined but cannot run inference | Green indicates peer connectivity, not model readiness. Confirm storage verification and initialization. |
| Storage verification fails | Mount the share on **every** node; inspect `/Volumes` for renamed mountpoints, check read permissions and model files, then choose **Verify Again**. |
| A node becomes black/clear | Its application and stage endpoints may be unavailable. Restart the node's MLXNet app and check connectivity. |
| A node is yellow | Only part of the node's service connectivity may be responding; inspect the peer and GPU-stage processes. |
| Model initialization fails | Check selected model compatibility, complete files, storage availability, memory overhead, and network connectivity. |
| The model runs slowly | Prefer wired Ethernet and inspect stage/network activity. Distributed sharding often trades speed for the ability to run larger models. |

## Leaving or forgetting a cluster

Use **Leave Cluster** on an individual joined node to return that Mac to standalone use. Use **Forget Cluster…** on the coordinator to request a cluster-wide reset. Matching, authenticated members can relay that request, but nodes that are offline may not receive it until they reconnect; verify the status of every node before assuming the whole cluster has been reset.

For cluster-wide forgetting, allow active inference to finish or become idle first. The operation should not delete model weights or unmount the shared repository.

## Privacy and network notes

Inference is designed to run locally across participating nodes. Model downloads, if initiated, require access to the selected model provider, and SMB/NAS traffic travels between your Macs and your storage server. Keep the cluster on a trusted network and avoid exposing MLXNet's peer services to the public internet.

## Project status

MLXNet is an actively evolving project. This guide reflects the user interface and workflow in **v0.40.38**. Confirm compatibility and test your own cluster before relying on it for production workloads.
