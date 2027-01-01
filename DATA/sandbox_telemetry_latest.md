# sandbox_telemetry_parse — 2027-01-01 13:50:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6261907 lines=8950
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4039 |
| `process_role_sample` | 4039 |
| `store_fuse_start` | 860 |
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
| `chromeBrowserPssKb` | {'int': 4039} |
| `chromeGpuPssKb` | {'int': 4039} |
| `chromeOtherPssKb` | {'int': 4039} |
| `chromeProcesses` | {'int': 4039} |
| `chromeProfiles` | {'int': 4039} |
| `chromeRendererMaxPssKb` | {'int': 4039} |
| `chromeRendererPssKb` | {'int': 4039} |
| `chromeRenderers` | {'int': 4039} |
| `chromeTabs` | {'int': 4039} |
| `chromeTabsProbedProfiles` | {'int': 4039} |
| `chromeUtilityPssKb` | {'int': 4039} |
| `desktopPssKb` | {'int': 4039} |
| `hostPssKb` | {'int': 4039} |
| `initMode` | {'str': 4039} |
| `kind` | {'str': 4039} |
| `memAvailableKb` | {'int': 4039} |
| `memTotalKb` | {'int': 4039} |
| `memoryTuning` | {'bool': 4039} |
| `otherPssKb` | {'int': 4039} |
| `processes` | {'int': 4039} |
| `pssFallbackProcesses` | {'int': 4039} |
| `pssShmemKb` | {'int': 4039} |
| `shmemKb` | {'int': 4039} |
| `systemdProcesses` | {'int': 4039} |
| `systemdPssKb` | {'int': 4039} |
| `tmpfsDevShmKb` | {'int': 4039} |
| `tmpfsOtherKb` | {'int': 4039} |
| `tmpfsRunKb` | {'int': 4039} |
| `tmpfsRunUserKb` | {'int': 4039} |
| `tmpfsTailnetKb` | {'int': 4039} |
| `tmpfsTotalUsedKb` | {'int': 4039} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4039} |
| `boundedLogPssKb` | {'int': 4039} |
| `boxNodeOtherPssKb` | {'int': 4039} |
| `boxSystemPssKb` | {'int': 4039} |
| `cookiePersistPssKb` | {'int': 4039} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4039} |
| `desktopOtherPssKb` | {'int': 4039} |
| `egressTunnelPssKb` | {'int': 4039} |
| `execDaemonPrimaryPssKb` | {'int': 4039} |
| `execDaemonWindowProcesses` | {'int': 4039} |
| `execDaemonWindowPssKb` | {'int': 4039} |
| `exitWatchPssKb` | {'int': 4039} |
| `kind` | {'str': 4039} |
| `memoryTuning` | {'bool': 4039} |
| `memoryWatchPssKb` | {'int': 4039} |
| `picomPssKb` | {'int': 4039} |
| `playwrightServerPssKb` | {'int': 4039} |
| `playwrightWorkerPssKb` | {'int': 4039} |
| `sandHostPssKb` | {'int': 4039} |
| `sessionSyncPssKb` | {'int': 4039} |
| `storeFusePssKb` | {'int': 4039} |
| `supervisorPssKb` | {'int': 4039} |
| `systemdJournaldPssKb` | {'int': 4039} |
| `systemdOtherPssKb` | {'int': 4039} |
| `trustAnchorsPssKb` | {'int': 4039} |
| `uaGovernorPssKb` | {'int': 4039} |
| `unrecognizedNodeProcesses` | {'int': 4039} |
| `unrecognizedNodePssKb` | {'int': 4039} |
| `unrecognizedOtherPssKb` | {'int': 4039} |
| `webBotAuthPssKb` | {'int': 4039} |
| `websockifyPssKb` | {'int': 4039} |
| `windowRouterPssKb` | {'int': 4039} |
| `x11vncPssKb` | {'int': 4039} |
| `xfcePanelPssKb` | {'int': 4039} |
| `xfwm4PssKb` | {'int': 4039} |
| `xvfbPssKb` | {'int': 4039} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 860} |
| `kind` | {'str': 860} |
| `source` | {'str': 860} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4039 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
