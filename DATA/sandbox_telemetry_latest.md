# sandbox_telemetry_parse — 2027-01-02 01:31:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7015175 lines=10024
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4525 |
| `process_role_sample` | 4525 |
| `store_fuse_start` | 962 |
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
| `chromeBrowserPssKb` | {'int': 4525} |
| `chromeGpuPssKb` | {'int': 4525} |
| `chromeOtherPssKb` | {'int': 4525} |
| `chromeProcesses` | {'int': 4525} |
| `chromeProfiles` | {'int': 4525} |
| `chromeRendererMaxPssKb` | {'int': 4525} |
| `chromeRendererPssKb` | {'int': 4525} |
| `chromeRenderers` | {'int': 4525} |
| `chromeTabs` | {'int': 4525} |
| `chromeTabsProbedProfiles` | {'int': 4525} |
| `chromeUtilityPssKb` | {'int': 4525} |
| `desktopPssKb` | {'int': 4525} |
| `hostPssKb` | {'int': 4525} |
| `initMode` | {'str': 4525} |
| `kind` | {'str': 4525} |
| `memAvailableKb` | {'int': 4525} |
| `memTotalKb` | {'int': 4525} |
| `memoryTuning` | {'bool': 4525} |
| `otherPssKb` | {'int': 4525} |
| `processes` | {'int': 4525} |
| `pssFallbackProcesses` | {'int': 4525} |
| `pssShmemKb` | {'int': 4525} |
| `shmemKb` | {'int': 4525} |
| `systemdProcesses` | {'int': 4525} |
| `systemdPssKb` | {'int': 4525} |
| `tmpfsDevShmKb` | {'int': 4525} |
| `tmpfsOtherKb` | {'int': 4525} |
| `tmpfsRunKb` | {'int': 4525} |
| `tmpfsRunUserKb` | {'int': 4525} |
| `tmpfsTailnetKb` | {'int': 4525} |
| `tmpfsTotalUsedKb` | {'int': 4525} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4525} |
| `boundedLogPssKb` | {'int': 4525} |
| `boxNodeOtherPssKb` | {'int': 4525} |
| `boxSystemPssKb` | {'int': 4525} |
| `cookiePersistPssKb` | {'int': 4525} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4525} |
| `desktopOtherPssKb` | {'int': 4525} |
| `egressTunnelPssKb` | {'int': 4525} |
| `execDaemonPrimaryPssKb` | {'int': 4525} |
| `execDaemonWindowProcesses` | {'int': 4525} |
| `execDaemonWindowPssKb` | {'int': 4525} |
| `exitWatchPssKb` | {'int': 4525} |
| `kind` | {'str': 4525} |
| `memoryTuning` | {'bool': 4525} |
| `memoryWatchPssKb` | {'int': 4525} |
| `picomPssKb` | {'int': 4525} |
| `playwrightServerPssKb` | {'int': 4525} |
| `playwrightWorkerPssKb` | {'int': 4525} |
| `sandHostPssKb` | {'int': 4525} |
| `sessionSyncPssKb` | {'int': 4525} |
| `storeFusePssKb` | {'int': 4525} |
| `supervisorPssKb` | {'int': 4525} |
| `systemdJournaldPssKb` | {'int': 4525} |
| `systemdOtherPssKb` | {'int': 4525} |
| `trustAnchorsPssKb` | {'int': 4525} |
| `uaGovernorPssKb` | {'int': 4525} |
| `unrecognizedNodeProcesses` | {'int': 4525} |
| `unrecognizedNodePssKb` | {'int': 4525} |
| `unrecognizedOtherPssKb` | {'int': 4525} |
| `webBotAuthPssKb` | {'int': 4525} |
| `websockifyPssKb` | {'int': 4525} |
| `windowRouterPssKb` | {'int': 4525} |
| `x11vncPssKb` | {'int': 4525} |
| `xfcePanelPssKb` | {'int': 4525} |
| `xfwm4PssKb` | {'int': 4525} |
| `xvfbPssKb` | {'int': 4525} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 962} |
| `kind` | {'str': 962} |
| `source` | {'str': 962} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4525 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
