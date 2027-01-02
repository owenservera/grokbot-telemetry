# sandbox_telemetry_parse — 2027-01-02 01:48:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7032276 lines=10049
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4536 |
| `process_role_sample` | 4536 |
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
| `chromeBrowserPssKb` | {'int': 4536} |
| `chromeGpuPssKb` | {'int': 4536} |
| `chromeOtherPssKb` | {'int': 4536} |
| `chromeProcesses` | {'int': 4536} |
| `chromeProfiles` | {'int': 4536} |
| `chromeRendererMaxPssKb` | {'int': 4536} |
| `chromeRendererPssKb` | {'int': 4536} |
| `chromeRenderers` | {'int': 4536} |
| `chromeTabs` | {'int': 4536} |
| `chromeTabsProbedProfiles` | {'int': 4536} |
| `chromeUtilityPssKb` | {'int': 4536} |
| `desktopPssKb` | {'int': 4536} |
| `hostPssKb` | {'int': 4536} |
| `initMode` | {'str': 4536} |
| `kind` | {'str': 4536} |
| `memAvailableKb` | {'int': 4536} |
| `memTotalKb` | {'int': 4536} |
| `memoryTuning` | {'bool': 4536} |
| `otherPssKb` | {'int': 4536} |
| `processes` | {'int': 4536} |
| `pssFallbackProcesses` | {'int': 4536} |
| `pssShmemKb` | {'int': 4536} |
| `shmemKb` | {'int': 4536} |
| `systemdProcesses` | {'int': 4536} |
| `systemdPssKb` | {'int': 4536} |
| `tmpfsDevShmKb` | {'int': 4536} |
| `tmpfsOtherKb` | {'int': 4536} |
| `tmpfsRunKb` | {'int': 4536} |
| `tmpfsRunUserKb` | {'int': 4536} |
| `tmpfsTailnetKb` | {'int': 4536} |
| `tmpfsTotalUsedKb` | {'int': 4536} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4536} |
| `boundedLogPssKb` | {'int': 4536} |
| `boxNodeOtherPssKb` | {'int': 4536} |
| `boxSystemPssKb` | {'int': 4536} |
| `cookiePersistPssKb` | {'int': 4536} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4536} |
| `desktopOtherPssKb` | {'int': 4536} |
| `egressTunnelPssKb` | {'int': 4536} |
| `execDaemonPrimaryPssKb` | {'int': 4536} |
| `execDaemonWindowProcesses` | {'int': 4536} |
| `execDaemonWindowPssKb` | {'int': 4536} |
| `exitWatchPssKb` | {'int': 4536} |
| `kind` | {'str': 4536} |
| `memoryTuning` | {'bool': 4536} |
| `memoryWatchPssKb` | {'int': 4536} |
| `picomPssKb` | {'int': 4536} |
| `playwrightServerPssKb` | {'int': 4536} |
| `playwrightWorkerPssKb` | {'int': 4536} |
| `sandHostPssKb` | {'int': 4536} |
| `sessionSyncPssKb` | {'int': 4536} |
| `storeFusePssKb` | {'int': 4536} |
| `supervisorPssKb` | {'int': 4536} |
| `systemdJournaldPssKb` | {'int': 4536} |
| `systemdOtherPssKb` | {'int': 4536} |
| `trustAnchorsPssKb` | {'int': 4536} |
| `uaGovernorPssKb` | {'int': 4536} |
| `unrecognizedNodeProcesses` | {'int': 4536} |
| `unrecognizedNodePssKb` | {'int': 4536} |
| `unrecognizedOtherPssKb` | {'int': 4536} |
| `webBotAuthPssKb` | {'int': 4536} |
| `websockifyPssKb` | {'int': 4536} |
| `windowRouterPssKb` | {'int': 4536} |
| `x11vncPssKb` | {'int': 4536} |
| `xfcePanelPssKb` | {'int': 4536} |
| `xfwm4PssKb` | {'int': 4536} |
| `xvfbPssKb` | {'int': 4536} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 965} |
| `kind` | {'str': 965} |
| `source` | {'str': 965} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4536 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
