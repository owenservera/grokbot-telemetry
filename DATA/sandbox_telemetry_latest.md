# sandbox_telemetry_parse — 2027-01-02 05:04:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7250660 lines=10358
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4677 |
| `process_role_sample` | 4677 |
| `store_fuse_start` | 992 |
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
| `chromeBrowserPssKb` | {'int': 4677} |
| `chromeGpuPssKb` | {'int': 4677} |
| `chromeOtherPssKb` | {'int': 4677} |
| `chromeProcesses` | {'int': 4677} |
| `chromeProfiles` | {'int': 4677} |
| `chromeRendererMaxPssKb` | {'int': 4677} |
| `chromeRendererPssKb` | {'int': 4677} |
| `chromeRenderers` | {'int': 4677} |
| `chromeTabs` | {'int': 4677} |
| `chromeTabsProbedProfiles` | {'int': 4677} |
| `chromeUtilityPssKb` | {'int': 4677} |
| `desktopPssKb` | {'int': 4677} |
| `hostPssKb` | {'int': 4677} |
| `initMode` | {'str': 4677} |
| `kind` | {'str': 4677} |
| `memAvailableKb` | {'int': 4677} |
| `memTotalKb` | {'int': 4677} |
| `memoryTuning` | {'bool': 4677} |
| `otherPssKb` | {'int': 4677} |
| `processes` | {'int': 4677} |
| `pssFallbackProcesses` | {'int': 4677} |
| `pssShmemKb` | {'int': 4677} |
| `shmemKb` | {'int': 4677} |
| `systemdProcesses` | {'int': 4677} |
| `systemdPssKb` | {'int': 4677} |
| `tmpfsDevShmKb` | {'int': 4677} |
| `tmpfsOtherKb` | {'int': 4677} |
| `tmpfsRunKb` | {'int': 4677} |
| `tmpfsRunUserKb` | {'int': 4677} |
| `tmpfsTailnetKb` | {'int': 4677} |
| `tmpfsTotalUsedKb` | {'int': 4677} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4677} |
| `boundedLogPssKb` | {'int': 4677} |
| `boxNodeOtherPssKb` | {'int': 4677} |
| `boxSystemPssKb` | {'int': 4677} |
| `cookiePersistPssKb` | {'int': 4677} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4677} |
| `desktopOtherPssKb` | {'int': 4677} |
| `egressTunnelPssKb` | {'int': 4677} |
| `execDaemonPrimaryPssKb` | {'int': 4677} |
| `execDaemonWindowProcesses` | {'int': 4677} |
| `execDaemonWindowPssKb` | {'int': 4677} |
| `exitWatchPssKb` | {'int': 4677} |
| `kind` | {'str': 4677} |
| `memoryTuning` | {'bool': 4677} |
| `memoryWatchPssKb` | {'int': 4677} |
| `picomPssKb` | {'int': 4677} |
| `playwrightServerPssKb` | {'int': 4677} |
| `playwrightWorkerPssKb` | {'int': 4677} |
| `sandHostPssKb` | {'int': 4677} |
| `sessionSyncPssKb` | {'int': 4677} |
| `storeFusePssKb` | {'int': 4677} |
| `supervisorPssKb` | {'int': 4677} |
| `systemdJournaldPssKb` | {'int': 4677} |
| `systemdOtherPssKb` | {'int': 4677} |
| `trustAnchorsPssKb` | {'int': 4677} |
| `uaGovernorPssKb` | {'int': 4677} |
| `unrecognizedNodeProcesses` | {'int': 4677} |
| `unrecognizedNodePssKb` | {'int': 4677} |
| `unrecognizedOtherPssKb` | {'int': 4677} |
| `webBotAuthPssKb` | {'int': 4677} |
| `websockifyPssKb` | {'int': 4677} |
| `windowRouterPssKb` | {'int': 4677} |
| `x11vncPssKb` | {'int': 4677} |
| `xfcePanelPssKb` | {'int': 4677} |
| `xfwm4PssKb` | {'int': 4677} |
| `xvfbPssKb` | {'int': 4677} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 992} |
| `kind` | {'str': 992} |
| `source` | {'str': 992} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4677 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
