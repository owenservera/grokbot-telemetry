# sandbox_telemetry_parse — 2027-01-02 01:53:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7039946 lines=10059
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4541 |
| `process_role_sample` | 4541 |
| `store_fuse_start` | 965 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 4541} |
| `chromeGpuPssKb` | {'int': 4541} |
| `chromeOtherPssKb` | {'int': 4541} |
| `chromeProcesses` | {'int': 4541} |
| `chromeProfiles` | {'int': 4541} |
| `chromeRendererMaxPssKb` | {'int': 4541} |
| `chromeRendererPssKb` | {'int': 4541} |
| `chromeRenderers` | {'int': 4541} |
| `chromeTabs` | {'int': 4541} |
| `chromeTabsProbedProfiles` | {'int': 4541} |
| `chromeUtilityPssKb` | {'int': 4541} |
| `desktopPssKb` | {'int': 4541} |
| `hostPssKb` | {'int': 4541} |
| `initMode` | {'str': 4541} |
| `kind` | {'str': 4541} |
| `memAvailableKb` | {'int': 4541} |
| `memTotalKb` | {'int': 4541} |
| `memoryTuning` | {'bool': 4541} |
| `otherPssKb` | {'int': 4541} |
| `processes` | {'int': 4541} |
| `pssFallbackProcesses` | {'int': 4541} |
| `pssShmemKb` | {'int': 4541} |
| `shmemKb` | {'int': 4541} |
| `systemdProcesses` | {'int': 4541} |
| `systemdPssKb` | {'int': 4541} |
| `tmpfsDevShmKb` | {'int': 4541} |
| `tmpfsOtherKb` | {'int': 4541} |
| `tmpfsRunKb` | {'int': 4541} |
| `tmpfsRunUserKb` | {'int': 4541} |
| `tmpfsTailnetKb` | {'int': 4541} |
| `tmpfsTotalUsedKb` | {'int': 4541} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4541} |
| `boundedLogPssKb` | {'int': 4541} |
| `boxNodeOtherPssKb` | {'int': 4541} |
| `boxSystemPssKb` | {'int': 4541} |
| `cookiePersistPssKb` | {'int': 4541} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4541} |
| `desktopOtherPssKb` | {'int': 4541} |
| `egressTunnelPssKb` | {'int': 4541} |
| `execDaemonPrimaryPssKb` | {'int': 4541} |
| `execDaemonWindowProcesses` | {'int': 4541} |
| `execDaemonWindowPssKb` | {'int': 4541} |
| `exitWatchPssKb` | {'int': 4541} |
| `kind` | {'str': 4541} |
| `memoryTuning` | {'bool': 4541} |
| `memoryWatchPssKb` | {'int': 4541} |
| `picomPssKb` | {'int': 4541} |
| `playwrightServerPssKb` | {'int': 4541} |
| `playwrightWorkerPssKb` | {'int': 4541} |
| `sandHostPssKb` | {'int': 4541} |
| `sessionSyncPssKb` | {'int': 4541} |
| `storeFusePssKb` | {'int': 4541} |
| `supervisorPssKb` | {'int': 4541} |
| `systemdJournaldPssKb` | {'int': 4541} |
| `systemdOtherPssKb` | {'int': 4541} |
| `trustAnchorsPssKb` | {'int': 4541} |
| `uaGovernorPssKb` | {'int': 4541} |
| `unrecognizedNodeProcesses` | {'int': 4541} |
| `unrecognizedNodePssKb` | {'int': 4541} |
| `unrecognizedOtherPssKb` | {'int': 4541} |
| `webBotAuthPssKb` | {'int': 4541} |
| `websockifyPssKb` | {'int': 4541} |
| `windowRouterPssKb` | {'int': 4541} |
| `x11vncPssKb` | {'int': 4541} |
| `xfcePanelPssKb` | {'int': 4541} |
| `xfwm4PssKb` | {'int': 4541} |
| `xvfbPssKb` | {'int': 4541} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 965} |
| `kind` | {'str': 965} |
| `source` | {'str': 965} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4541 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
