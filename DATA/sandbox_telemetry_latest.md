# sandbox_telemetry_parse — 2027-01-01 05:12:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5713800 lines=8156
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3686 |
| `process_role_sample` | 3686 |
| `store_fuse_start` | 772 |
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
| `chromeBrowserPssKb` | {'int': 3686} |
| `chromeGpuPssKb` | {'int': 3686} |
| `chromeOtherPssKb` | {'int': 3686} |
| `chromeProcesses` | {'int': 3686} |
| `chromeProfiles` | {'int': 3686} |
| `chromeRendererMaxPssKb` | {'int': 3686} |
| `chromeRendererPssKb` | {'int': 3686} |
| `chromeRenderers` | {'int': 3686} |
| `chromeTabs` | {'int': 3686} |
| `chromeTabsProbedProfiles` | {'int': 3686} |
| `chromeUtilityPssKb` | {'int': 3686} |
| `desktopPssKb` | {'int': 3686} |
| `hostPssKb` | {'int': 3686} |
| `initMode` | {'str': 3686} |
| `kind` | {'str': 3686} |
| `memAvailableKb` | {'int': 3686} |
| `memTotalKb` | {'int': 3686} |
| `memoryTuning` | {'bool': 3686} |
| `otherPssKb` | {'int': 3686} |
| `processes` | {'int': 3686} |
| `pssFallbackProcesses` | {'int': 3686} |
| `pssShmemKb` | {'int': 3686} |
| `shmemKb` | {'int': 3686} |
| `systemdProcesses` | {'int': 3686} |
| `systemdPssKb` | {'int': 3686} |
| `tmpfsDevShmKb` | {'int': 3686} |
| `tmpfsOtherKb` | {'int': 3686} |
| `tmpfsRunKb` | {'int': 3686} |
| `tmpfsRunUserKb` | {'int': 3686} |
| `tmpfsTailnetKb` | {'int': 3686} |
| `tmpfsTotalUsedKb` | {'int': 3686} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3686} |
| `boundedLogPssKb` | {'int': 3686} |
| `boxNodeOtherPssKb` | {'int': 3686} |
| `boxSystemPssKb` | {'int': 3686} |
| `cookiePersistPssKb` | {'int': 3686} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3686} |
| `desktopOtherPssKb` | {'int': 3686} |
| `egressTunnelPssKb` | {'int': 3686} |
| `execDaemonPrimaryPssKb` | {'int': 3686} |
| `execDaemonWindowProcesses` | {'int': 3686} |
| `execDaemonWindowPssKb` | {'int': 3686} |
| `exitWatchPssKb` | {'int': 3686} |
| `kind` | {'str': 3686} |
| `memoryTuning` | {'bool': 3686} |
| `memoryWatchPssKb` | {'int': 3686} |
| `picomPssKb` | {'int': 3686} |
| `playwrightServerPssKb` | {'int': 3686} |
| `playwrightWorkerPssKb` | {'int': 3686} |
| `sandHostPssKb` | {'int': 3686} |
| `sessionSyncPssKb` | {'int': 3686} |
| `storeFusePssKb` | {'int': 3686} |
| `supervisorPssKb` | {'int': 3686} |
| `systemdJournaldPssKb` | {'int': 3686} |
| `systemdOtherPssKb` | {'int': 3686} |
| `trustAnchorsPssKb` | {'int': 3686} |
| `uaGovernorPssKb` | {'int': 3686} |
| `unrecognizedNodeProcesses` | {'int': 3686} |
| `unrecognizedNodePssKb` | {'int': 3686} |
| `unrecognizedOtherPssKb` | {'int': 3686} |
| `webBotAuthPssKb` | {'int': 3686} |
| `websockifyPssKb` | {'int': 3686} |
| `windowRouterPssKb` | {'int': 3686} |
| `x11vncPssKb` | {'int': 3686} |
| `xfcePanelPssKb` | {'int': 3686} |
| `xfwm4PssKb` | {'int': 3686} |
| `xvfbPssKb` | {'int': 3686} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 772} |
| `kind` | {'str': 772} |
| `source` | {'str': 772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3686 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
