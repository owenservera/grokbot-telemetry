# sandbox_telemetry_parse — 2027-01-02 14:30:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7860292 lines=11232
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5070 |
| `process_role_sample` | 5070 |
| `store_fuse_start` | 1080 |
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
| `chromeBrowserPssKb` | {'int': 5070} |
| `chromeGpuPssKb` | {'int': 5070} |
| `chromeOtherPssKb` | {'int': 5070} |
| `chromeProcesses` | {'int': 5070} |
| `chromeProfiles` | {'int': 5070} |
| `chromeRendererMaxPssKb` | {'int': 5070} |
| `chromeRendererPssKb` | {'int': 5070} |
| `chromeRenderers` | {'int': 5070} |
| `chromeTabs` | {'int': 5070} |
| `chromeTabsProbedProfiles` | {'int': 5070} |
| `chromeUtilityPssKb` | {'int': 5070} |
| `desktopPssKb` | {'int': 5070} |
| `hostPssKb` | {'int': 5070} |
| `initMode` | {'str': 5070} |
| `kind` | {'str': 5070} |
| `memAvailableKb` | {'int': 5070} |
| `memTotalKb` | {'int': 5070} |
| `memoryTuning` | {'bool': 5070} |
| `otherPssKb` | {'int': 5070} |
| `processes` | {'int': 5070} |
| `pssFallbackProcesses` | {'int': 5070} |
| `pssShmemKb` | {'int': 5070} |
| `shmemKb` | {'int': 5070} |
| `systemdProcesses` | {'int': 5070} |
| `systemdPssKb` | {'int': 5070} |
| `tmpfsDevShmKb` | {'int': 5070} |
| `tmpfsOtherKb` | {'int': 5070} |
| `tmpfsRunKb` | {'int': 5070} |
| `tmpfsRunUserKb` | {'int': 5070} |
| `tmpfsTailnetKb` | {'int': 5070} |
| `tmpfsTotalUsedKb` | {'int': 5070} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5070} |
| `boundedLogPssKb` | {'int': 5070} |
| `boxNodeOtherPssKb` | {'int': 5070} |
| `boxSystemPssKb` | {'int': 5070} |
| `cookiePersistPssKb` | {'int': 5070} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5070} |
| `desktopOtherPssKb` | {'int': 5070} |
| `egressTunnelPssKb` | {'int': 5070} |
| `execDaemonPrimaryPssKb` | {'int': 5070} |
| `execDaemonWindowProcesses` | {'int': 5070} |
| `execDaemonWindowPssKb` | {'int': 5070} |
| `exitWatchPssKb` | {'int': 5070} |
| `kind` | {'str': 5070} |
| `memoryTuning` | {'bool': 5070} |
| `memoryWatchPssKb` | {'int': 5070} |
| `picomPssKb` | {'int': 5070} |
| `playwrightServerPssKb` | {'int': 5070} |
| `playwrightWorkerPssKb` | {'int': 5070} |
| `sandHostPssKb` | {'int': 5070} |
| `sessionSyncPssKb` | {'int': 5070} |
| `storeFusePssKb` | {'int': 5070} |
| `supervisorPssKb` | {'int': 5070} |
| `systemdJournaldPssKb` | {'int': 5070} |
| `systemdOtherPssKb` | {'int': 5070} |
| `trustAnchorsPssKb` | {'int': 5070} |
| `uaGovernorPssKb` | {'int': 5070} |
| `unrecognizedNodeProcesses` | {'int': 5070} |
| `unrecognizedNodePssKb` | {'int': 5070} |
| `unrecognizedOtherPssKb` | {'int': 5070} |
| `webBotAuthPssKb` | {'int': 5070} |
| `websockifyPssKb` | {'int': 5070} |
| `windowRouterPssKb` | {'int': 5070} |
| `x11vncPssKb` | {'int': 5070} |
| `xfcePanelPssKb` | {'int': 5070} |
| `xfwm4PssKb` | {'int': 5070} |
| `xvfbPssKb` | {'int': 5070} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1080} |
| `kind` | {'str': 1080} |
| `source` | {'str': 1080} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5070 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
