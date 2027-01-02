# sandbox_telemetry_parse — 2027-01-02 15:25:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7914541 lines=11309
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5105 |
| `process_role_sample` | 5105 |
| `store_fuse_start` | 1087 |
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
| `chromeBrowserPssKb` | {'int': 5105} |
| `chromeGpuPssKb` | {'int': 5105} |
| `chromeOtherPssKb` | {'int': 5105} |
| `chromeProcesses` | {'int': 5105} |
| `chromeProfiles` | {'int': 5105} |
| `chromeRendererMaxPssKb` | {'int': 5105} |
| `chromeRendererPssKb` | {'int': 5105} |
| `chromeRenderers` | {'int': 5105} |
| `chromeTabs` | {'int': 5105} |
| `chromeTabsProbedProfiles` | {'int': 5105} |
| `chromeUtilityPssKb` | {'int': 5105} |
| `desktopPssKb` | {'int': 5105} |
| `hostPssKb` | {'int': 5105} |
| `initMode` | {'str': 5105} |
| `kind` | {'str': 5105} |
| `memAvailableKb` | {'int': 5105} |
| `memTotalKb` | {'int': 5105} |
| `memoryTuning` | {'bool': 5105} |
| `otherPssKb` | {'int': 5105} |
| `processes` | {'int': 5105} |
| `pssFallbackProcesses` | {'int': 5105} |
| `pssShmemKb` | {'int': 5105} |
| `shmemKb` | {'int': 5105} |
| `systemdProcesses` | {'int': 5105} |
| `systemdPssKb` | {'int': 5105} |
| `tmpfsDevShmKb` | {'int': 5105} |
| `tmpfsOtherKb` | {'int': 5105} |
| `tmpfsRunKb` | {'int': 5105} |
| `tmpfsRunUserKb` | {'int': 5105} |
| `tmpfsTailnetKb` | {'int': 5105} |
| `tmpfsTotalUsedKb` | {'int': 5105} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5105} |
| `boundedLogPssKb` | {'int': 5105} |
| `boxNodeOtherPssKb` | {'int': 5105} |
| `boxSystemPssKb` | {'int': 5105} |
| `cookiePersistPssKb` | {'int': 5105} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5105} |
| `desktopOtherPssKb` | {'int': 5105} |
| `egressTunnelPssKb` | {'int': 5105} |
| `execDaemonPrimaryPssKb` | {'int': 5105} |
| `execDaemonWindowProcesses` | {'int': 5105} |
| `execDaemonWindowPssKb` | {'int': 5105} |
| `exitWatchPssKb` | {'int': 5105} |
| `kind` | {'str': 5105} |
| `memoryTuning` | {'bool': 5105} |
| `memoryWatchPssKb` | {'int': 5105} |
| `picomPssKb` | {'int': 5105} |
| `playwrightServerPssKb` | {'int': 5105} |
| `playwrightWorkerPssKb` | {'int': 5105} |
| `sandHostPssKb` | {'int': 5105} |
| `sessionSyncPssKb` | {'int': 5105} |
| `storeFusePssKb` | {'int': 5105} |
| `supervisorPssKb` | {'int': 5105} |
| `systemdJournaldPssKb` | {'int': 5105} |
| `systemdOtherPssKb` | {'int': 5105} |
| `trustAnchorsPssKb` | {'int': 5105} |
| `uaGovernorPssKb` | {'int': 5105} |
| `unrecognizedNodeProcesses` | {'int': 5105} |
| `unrecognizedNodePssKb` | {'int': 5105} |
| `unrecognizedOtherPssKb` | {'int': 5105} |
| `webBotAuthPssKb` | {'int': 5105} |
| `websockifyPssKb` | {'int': 5105} |
| `windowRouterPssKb` | {'int': 5105} |
| `x11vncPssKb` | {'int': 5105} |
| `xfcePanelPssKb` | {'int': 5105} |
| `xfwm4PssKb` | {'int': 5105} |
| `xvfbPssKb` | {'int': 5105} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1087} |
| `kind` | {'str': 1087} |
| `source` | {'str': 1087} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5105 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
