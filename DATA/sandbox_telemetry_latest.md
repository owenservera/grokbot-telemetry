# sandbox_telemetry_parse — 2027-01-01 06:09:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5775890 lines=8246
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3726 |
| `process_role_sample` | 3726 |
| `store_fuse_start` | 782 |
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
| `chromeBrowserPssKb` | {'int': 3726} |
| `chromeGpuPssKb` | {'int': 3726} |
| `chromeOtherPssKb` | {'int': 3726} |
| `chromeProcesses` | {'int': 3726} |
| `chromeProfiles` | {'int': 3726} |
| `chromeRendererMaxPssKb` | {'int': 3726} |
| `chromeRendererPssKb` | {'int': 3726} |
| `chromeRenderers` | {'int': 3726} |
| `chromeTabs` | {'int': 3726} |
| `chromeTabsProbedProfiles` | {'int': 3726} |
| `chromeUtilityPssKb` | {'int': 3726} |
| `desktopPssKb` | {'int': 3726} |
| `hostPssKb` | {'int': 3726} |
| `initMode` | {'str': 3726} |
| `kind` | {'str': 3726} |
| `memAvailableKb` | {'int': 3726} |
| `memTotalKb` | {'int': 3726} |
| `memoryTuning` | {'bool': 3726} |
| `otherPssKb` | {'int': 3726} |
| `processes` | {'int': 3726} |
| `pssFallbackProcesses` | {'int': 3726} |
| `pssShmemKb` | {'int': 3726} |
| `shmemKb` | {'int': 3726} |
| `systemdProcesses` | {'int': 3726} |
| `systemdPssKb` | {'int': 3726} |
| `tmpfsDevShmKb` | {'int': 3726} |
| `tmpfsOtherKb` | {'int': 3726} |
| `tmpfsRunKb` | {'int': 3726} |
| `tmpfsRunUserKb` | {'int': 3726} |
| `tmpfsTailnetKb` | {'int': 3726} |
| `tmpfsTotalUsedKb` | {'int': 3726} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3726} |
| `boundedLogPssKb` | {'int': 3726} |
| `boxNodeOtherPssKb` | {'int': 3726} |
| `boxSystemPssKb` | {'int': 3726} |
| `cookiePersistPssKb` | {'int': 3726} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3726} |
| `desktopOtherPssKb` | {'int': 3726} |
| `egressTunnelPssKb` | {'int': 3726} |
| `execDaemonPrimaryPssKb` | {'int': 3726} |
| `execDaemonWindowProcesses` | {'int': 3726} |
| `execDaemonWindowPssKb` | {'int': 3726} |
| `exitWatchPssKb` | {'int': 3726} |
| `kind` | {'str': 3726} |
| `memoryTuning` | {'bool': 3726} |
| `memoryWatchPssKb` | {'int': 3726} |
| `picomPssKb` | {'int': 3726} |
| `playwrightServerPssKb` | {'int': 3726} |
| `playwrightWorkerPssKb` | {'int': 3726} |
| `sandHostPssKb` | {'int': 3726} |
| `sessionSyncPssKb` | {'int': 3726} |
| `storeFusePssKb` | {'int': 3726} |
| `supervisorPssKb` | {'int': 3726} |
| `systemdJournaldPssKb` | {'int': 3726} |
| `systemdOtherPssKb` | {'int': 3726} |
| `trustAnchorsPssKb` | {'int': 3726} |
| `uaGovernorPssKb` | {'int': 3726} |
| `unrecognizedNodeProcesses` | {'int': 3726} |
| `unrecognizedNodePssKb` | {'int': 3726} |
| `unrecognizedOtherPssKb` | {'int': 3726} |
| `webBotAuthPssKb` | {'int': 3726} |
| `websockifyPssKb` | {'int': 3726} |
| `windowRouterPssKb` | {'int': 3726} |
| `x11vncPssKb` | {'int': 3726} |
| `xfcePanelPssKb` | {'int': 3726} |
| `xfwm4PssKb` | {'int': 3726} |
| `xvfbPssKb` | {'int': 3726} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 782} |
| `kind` | {'str': 782} |
| `source` | {'str': 782} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3726 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
