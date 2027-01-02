# sandbox_telemetry_parse — 2027-01-02 16:14:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7980843 lines=11399
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5148 |
| `process_role_sample` | 5148 |
| `store_fuse_start` | 1091 |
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
| `chromeBrowserPssKb` | {'int': 5148} |
| `chromeGpuPssKb` | {'int': 5148} |
| `chromeOtherPssKb` | {'int': 5148} |
| `chromeProcesses` | {'int': 5148} |
| `chromeProfiles` | {'int': 5148} |
| `chromeRendererMaxPssKb` | {'int': 5148} |
| `chromeRendererPssKb` | {'int': 5148} |
| `chromeRenderers` | {'int': 5148} |
| `chromeTabs` | {'int': 5148} |
| `chromeTabsProbedProfiles` | {'int': 5148} |
| `chromeUtilityPssKb` | {'int': 5148} |
| `desktopPssKb` | {'int': 5148} |
| `hostPssKb` | {'int': 5148} |
| `initMode` | {'str': 5148} |
| `kind` | {'str': 5148} |
| `memAvailableKb` | {'int': 5148} |
| `memTotalKb` | {'int': 5148} |
| `memoryTuning` | {'bool': 5148} |
| `otherPssKb` | {'int': 5148} |
| `processes` | {'int': 5148} |
| `pssFallbackProcesses` | {'int': 5148} |
| `pssShmemKb` | {'int': 5148} |
| `shmemKb` | {'int': 5148} |
| `systemdProcesses` | {'int': 5148} |
| `systemdPssKb` | {'int': 5148} |
| `tmpfsDevShmKb` | {'int': 5148} |
| `tmpfsOtherKb` | {'int': 5148} |
| `tmpfsRunKb` | {'int': 5148} |
| `tmpfsRunUserKb` | {'int': 5148} |
| `tmpfsTailnetKb` | {'int': 5148} |
| `tmpfsTotalUsedKb` | {'int': 5148} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5148} |
| `boundedLogPssKb` | {'int': 5148} |
| `boxNodeOtherPssKb` | {'int': 5148} |
| `boxSystemPssKb` | {'int': 5148} |
| `cookiePersistPssKb` | {'int': 5148} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5148} |
| `desktopOtherPssKb` | {'int': 5148} |
| `egressTunnelPssKb` | {'int': 5148} |
| `execDaemonPrimaryPssKb` | {'int': 5148} |
| `execDaemonWindowProcesses` | {'int': 5148} |
| `execDaemonWindowPssKb` | {'int': 5148} |
| `exitWatchPssKb` | {'int': 5148} |
| `kind` | {'str': 5148} |
| `memoryTuning` | {'bool': 5148} |
| `memoryWatchPssKb` | {'int': 5148} |
| `picomPssKb` | {'int': 5148} |
| `playwrightServerPssKb` | {'int': 5148} |
| `playwrightWorkerPssKb` | {'int': 5148} |
| `sandHostPssKb` | {'int': 5148} |
| `sessionSyncPssKb` | {'int': 5148} |
| `storeFusePssKb` | {'int': 5148} |
| `supervisorPssKb` | {'int': 5148} |
| `systemdJournaldPssKb` | {'int': 5148} |
| `systemdOtherPssKb` | {'int': 5148} |
| `trustAnchorsPssKb` | {'int': 5148} |
| `uaGovernorPssKb` | {'int': 5148} |
| `unrecognizedNodeProcesses` | {'int': 5148} |
| `unrecognizedNodePssKb` | {'int': 5148} |
| `unrecognizedOtherPssKb` | {'int': 5148} |
| `webBotAuthPssKb` | {'int': 5148} |
| `websockifyPssKb` | {'int': 5148} |
| `windowRouterPssKb` | {'int': 5148} |
| `x11vncPssKb` | {'int': 5148} |
| `xfcePanelPssKb` | {'int': 5148} |
| `xfwm4PssKb` | {'int': 5148} |
| `xvfbPssKb` | {'int': 5148} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1091} |
| `kind` | {'str': 1091} |
| `source` | {'str': 1091} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5148 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
