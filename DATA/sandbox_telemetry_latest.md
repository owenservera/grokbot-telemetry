# sandbox_telemetry_parse — 2027-01-02 01:48:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7033810 lines=10051
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4537 |
| `process_role_sample` | 4537 |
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
| `chromeBrowserPssKb` | {'int': 4537} |
| `chromeGpuPssKb` | {'int': 4537} |
| `chromeOtherPssKb` | {'int': 4537} |
| `chromeProcesses` | {'int': 4537} |
| `chromeProfiles` | {'int': 4537} |
| `chromeRendererMaxPssKb` | {'int': 4537} |
| `chromeRendererPssKb` | {'int': 4537} |
| `chromeRenderers` | {'int': 4537} |
| `chromeTabs` | {'int': 4537} |
| `chromeTabsProbedProfiles` | {'int': 4537} |
| `chromeUtilityPssKb` | {'int': 4537} |
| `desktopPssKb` | {'int': 4537} |
| `hostPssKb` | {'int': 4537} |
| `initMode` | {'str': 4537} |
| `kind` | {'str': 4537} |
| `memAvailableKb` | {'int': 4537} |
| `memTotalKb` | {'int': 4537} |
| `memoryTuning` | {'bool': 4537} |
| `otherPssKb` | {'int': 4537} |
| `processes` | {'int': 4537} |
| `pssFallbackProcesses` | {'int': 4537} |
| `pssShmemKb` | {'int': 4537} |
| `shmemKb` | {'int': 4537} |
| `systemdProcesses` | {'int': 4537} |
| `systemdPssKb` | {'int': 4537} |
| `tmpfsDevShmKb` | {'int': 4537} |
| `tmpfsOtherKb` | {'int': 4537} |
| `tmpfsRunKb` | {'int': 4537} |
| `tmpfsRunUserKb` | {'int': 4537} |
| `tmpfsTailnetKb` | {'int': 4537} |
| `tmpfsTotalUsedKb` | {'int': 4537} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4537} |
| `boundedLogPssKb` | {'int': 4537} |
| `boxNodeOtherPssKb` | {'int': 4537} |
| `boxSystemPssKb` | {'int': 4537} |
| `cookiePersistPssKb` | {'int': 4537} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4537} |
| `desktopOtherPssKb` | {'int': 4537} |
| `egressTunnelPssKb` | {'int': 4537} |
| `execDaemonPrimaryPssKb` | {'int': 4537} |
| `execDaemonWindowProcesses` | {'int': 4537} |
| `execDaemonWindowPssKb` | {'int': 4537} |
| `exitWatchPssKb` | {'int': 4537} |
| `kind` | {'str': 4537} |
| `memoryTuning` | {'bool': 4537} |
| `memoryWatchPssKb` | {'int': 4537} |
| `picomPssKb` | {'int': 4537} |
| `playwrightServerPssKb` | {'int': 4537} |
| `playwrightWorkerPssKb` | {'int': 4537} |
| `sandHostPssKb` | {'int': 4537} |
| `sessionSyncPssKb` | {'int': 4537} |
| `storeFusePssKb` | {'int': 4537} |
| `supervisorPssKb` | {'int': 4537} |
| `systemdJournaldPssKb` | {'int': 4537} |
| `systemdOtherPssKb` | {'int': 4537} |
| `trustAnchorsPssKb` | {'int': 4537} |
| `uaGovernorPssKb` | {'int': 4537} |
| `unrecognizedNodeProcesses` | {'int': 4537} |
| `unrecognizedNodePssKb` | {'int': 4537} |
| `unrecognizedOtherPssKb` | {'int': 4537} |
| `webBotAuthPssKb` | {'int': 4537} |
| `websockifyPssKb` | {'int': 4537} |
| `windowRouterPssKb` | {'int': 4537} |
| `x11vncPssKb` | {'int': 4537} |
| `xfcePanelPssKb` | {'int': 4537} |
| `xfwm4PssKb` | {'int': 4537} |
| `xvfbPssKb` | {'int': 4537} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 965} |
| `kind` | {'str': 965} |
| `source` | {'str': 965} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4537 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
