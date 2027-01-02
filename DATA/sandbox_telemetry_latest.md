# sandbox_telemetry_parse — 2027-01-02 16:32:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8005549 lines=11433
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5164 |
| `process_role_sample` | 5164 |
| `store_fuse_start` | 1093 |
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
| `chromeBrowserPssKb` | {'int': 5164} |
| `chromeGpuPssKb` | {'int': 5164} |
| `chromeOtherPssKb` | {'int': 5164} |
| `chromeProcesses` | {'int': 5164} |
| `chromeProfiles` | {'int': 5164} |
| `chromeRendererMaxPssKb` | {'int': 5164} |
| `chromeRendererPssKb` | {'int': 5164} |
| `chromeRenderers` | {'int': 5164} |
| `chromeTabs` | {'int': 5164} |
| `chromeTabsProbedProfiles` | {'int': 5164} |
| `chromeUtilityPssKb` | {'int': 5164} |
| `desktopPssKb` | {'int': 5164} |
| `hostPssKb` | {'int': 5164} |
| `initMode` | {'str': 5164} |
| `kind` | {'str': 5164} |
| `memAvailableKb` | {'int': 5164} |
| `memTotalKb` | {'int': 5164} |
| `memoryTuning` | {'bool': 5164} |
| `otherPssKb` | {'int': 5164} |
| `processes` | {'int': 5164} |
| `pssFallbackProcesses` | {'int': 5164} |
| `pssShmemKb` | {'int': 5164} |
| `shmemKb` | {'int': 5164} |
| `systemdProcesses` | {'int': 5164} |
| `systemdPssKb` | {'int': 5164} |
| `tmpfsDevShmKb` | {'int': 5164} |
| `tmpfsOtherKb` | {'int': 5164} |
| `tmpfsRunKb` | {'int': 5164} |
| `tmpfsRunUserKb` | {'int': 5164} |
| `tmpfsTailnetKb` | {'int': 5164} |
| `tmpfsTotalUsedKb` | {'int': 5164} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5164} |
| `boundedLogPssKb` | {'int': 5164} |
| `boxNodeOtherPssKb` | {'int': 5164} |
| `boxSystemPssKb` | {'int': 5164} |
| `cookiePersistPssKb` | {'int': 5164} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5164} |
| `desktopOtherPssKb` | {'int': 5164} |
| `egressTunnelPssKb` | {'int': 5164} |
| `execDaemonPrimaryPssKb` | {'int': 5164} |
| `execDaemonWindowProcesses` | {'int': 5164} |
| `execDaemonWindowPssKb` | {'int': 5164} |
| `exitWatchPssKb` | {'int': 5164} |
| `kind` | {'str': 5164} |
| `memoryTuning` | {'bool': 5164} |
| `memoryWatchPssKb` | {'int': 5164} |
| `picomPssKb` | {'int': 5164} |
| `playwrightServerPssKb` | {'int': 5164} |
| `playwrightWorkerPssKb` | {'int': 5164} |
| `sandHostPssKb` | {'int': 5164} |
| `sessionSyncPssKb` | {'int': 5164} |
| `storeFusePssKb` | {'int': 5164} |
| `supervisorPssKb` | {'int': 5164} |
| `systemdJournaldPssKb` | {'int': 5164} |
| `systemdOtherPssKb` | {'int': 5164} |
| `trustAnchorsPssKb` | {'int': 5164} |
| `uaGovernorPssKb` | {'int': 5164} |
| `unrecognizedNodeProcesses` | {'int': 5164} |
| `unrecognizedNodePssKb` | {'int': 5164} |
| `unrecognizedOtherPssKb` | {'int': 5164} |
| `webBotAuthPssKb` | {'int': 5164} |
| `websockifyPssKb` | {'int': 5164} |
| `windowRouterPssKb` | {'int': 5164} |
| `x11vncPssKb` | {'int': 5164} |
| `xfcePanelPssKb` | {'int': 5164} |
| `xfwm4PssKb` | {'int': 5164} |
| `xvfbPssKb` | {'int': 5164} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1093} |
| `kind` | {'str': 1093} |
| `source` | {'str': 1093} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5164 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
