# sandbox_telemetry_parse — 2027-01-01 13:45:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6257233 lines=8943
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4036 |
| `process_role_sample` | 4036 |
| `store_fuse_start` | 859 |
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
| `chromeBrowserPssKb` | {'int': 4036} |
| `chromeGpuPssKb` | {'int': 4036} |
| `chromeOtherPssKb` | {'int': 4036} |
| `chromeProcesses` | {'int': 4036} |
| `chromeProfiles` | {'int': 4036} |
| `chromeRendererMaxPssKb` | {'int': 4036} |
| `chromeRendererPssKb` | {'int': 4036} |
| `chromeRenderers` | {'int': 4036} |
| `chromeTabs` | {'int': 4036} |
| `chromeTabsProbedProfiles` | {'int': 4036} |
| `chromeUtilityPssKb` | {'int': 4036} |
| `desktopPssKb` | {'int': 4036} |
| `hostPssKb` | {'int': 4036} |
| `initMode` | {'str': 4036} |
| `kind` | {'str': 4036} |
| `memAvailableKb` | {'int': 4036} |
| `memTotalKb` | {'int': 4036} |
| `memoryTuning` | {'bool': 4036} |
| `otherPssKb` | {'int': 4036} |
| `processes` | {'int': 4036} |
| `pssFallbackProcesses` | {'int': 4036} |
| `pssShmemKb` | {'int': 4036} |
| `shmemKb` | {'int': 4036} |
| `systemdProcesses` | {'int': 4036} |
| `systemdPssKb` | {'int': 4036} |
| `tmpfsDevShmKb` | {'int': 4036} |
| `tmpfsOtherKb` | {'int': 4036} |
| `tmpfsRunKb` | {'int': 4036} |
| `tmpfsRunUserKb` | {'int': 4036} |
| `tmpfsTailnetKb` | {'int': 4036} |
| `tmpfsTotalUsedKb` | {'int': 4036} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4036} |
| `boundedLogPssKb` | {'int': 4036} |
| `boxNodeOtherPssKb` | {'int': 4036} |
| `boxSystemPssKb` | {'int': 4036} |
| `cookiePersistPssKb` | {'int': 4036} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4036} |
| `desktopOtherPssKb` | {'int': 4036} |
| `egressTunnelPssKb` | {'int': 4036} |
| `execDaemonPrimaryPssKb` | {'int': 4036} |
| `execDaemonWindowProcesses` | {'int': 4036} |
| `execDaemonWindowPssKb` | {'int': 4036} |
| `exitWatchPssKb` | {'int': 4036} |
| `kind` | {'str': 4036} |
| `memoryTuning` | {'bool': 4036} |
| `memoryWatchPssKb` | {'int': 4036} |
| `picomPssKb` | {'int': 4036} |
| `playwrightServerPssKb` | {'int': 4036} |
| `playwrightWorkerPssKb` | {'int': 4036} |
| `sandHostPssKb` | {'int': 4036} |
| `sessionSyncPssKb` | {'int': 4036} |
| `storeFusePssKb` | {'int': 4036} |
| `supervisorPssKb` | {'int': 4036} |
| `systemdJournaldPssKb` | {'int': 4036} |
| `systemdOtherPssKb` | {'int': 4036} |
| `trustAnchorsPssKb` | {'int': 4036} |
| `uaGovernorPssKb` | {'int': 4036} |
| `unrecognizedNodeProcesses` | {'int': 4036} |
| `unrecognizedNodePssKb` | {'int': 4036} |
| `unrecognizedOtherPssKb` | {'int': 4036} |
| `webBotAuthPssKb` | {'int': 4036} |
| `websockifyPssKb` | {'int': 4036} |
| `windowRouterPssKb` | {'int': 4036} |
| `x11vncPssKb` | {'int': 4036} |
| `xfcePanelPssKb` | {'int': 4036} |
| `xfwm4PssKb` | {'int': 4036} |
| `xvfbPssKb` | {'int': 4036} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 859} |
| `kind` | {'str': 859} |
| `source` | {'str': 859} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4036 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
