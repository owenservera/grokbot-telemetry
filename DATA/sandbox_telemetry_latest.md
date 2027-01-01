# sandbox_telemetry_parse — 2027-01-01 18:38:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6578264 lines=9403
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4243 |
| `process_role_sample` | 4243 |
| `store_fuse_start` | 905 |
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
| `chromeBrowserPssKb` | {'int': 4243} |
| `chromeGpuPssKb` | {'int': 4243} |
| `chromeOtherPssKb` | {'int': 4243} |
| `chromeProcesses` | {'int': 4243} |
| `chromeProfiles` | {'int': 4243} |
| `chromeRendererMaxPssKb` | {'int': 4243} |
| `chromeRendererPssKb` | {'int': 4243} |
| `chromeRenderers` | {'int': 4243} |
| `chromeTabs` | {'int': 4243} |
| `chromeTabsProbedProfiles` | {'int': 4243} |
| `chromeUtilityPssKb` | {'int': 4243} |
| `desktopPssKb` | {'int': 4243} |
| `hostPssKb` | {'int': 4243} |
| `initMode` | {'str': 4243} |
| `kind` | {'str': 4243} |
| `memAvailableKb` | {'int': 4243} |
| `memTotalKb` | {'int': 4243} |
| `memoryTuning` | {'bool': 4243} |
| `otherPssKb` | {'int': 4243} |
| `processes` | {'int': 4243} |
| `pssFallbackProcesses` | {'int': 4243} |
| `pssShmemKb` | {'int': 4243} |
| `shmemKb` | {'int': 4243} |
| `systemdProcesses` | {'int': 4243} |
| `systemdPssKb` | {'int': 4243} |
| `tmpfsDevShmKb` | {'int': 4243} |
| `tmpfsOtherKb` | {'int': 4243} |
| `tmpfsRunKb` | {'int': 4243} |
| `tmpfsRunUserKb` | {'int': 4243} |
| `tmpfsTailnetKb` | {'int': 4243} |
| `tmpfsTotalUsedKb` | {'int': 4243} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4243} |
| `boundedLogPssKb` | {'int': 4243} |
| `boxNodeOtherPssKb` | {'int': 4243} |
| `boxSystemPssKb` | {'int': 4243} |
| `cookiePersistPssKb` | {'int': 4243} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4243} |
| `desktopOtherPssKb` | {'int': 4243} |
| `egressTunnelPssKb` | {'int': 4243} |
| `execDaemonPrimaryPssKb` | {'int': 4243} |
| `execDaemonWindowProcesses` | {'int': 4243} |
| `execDaemonWindowPssKb` | {'int': 4243} |
| `exitWatchPssKb` | {'int': 4243} |
| `kind` | {'str': 4243} |
| `memoryTuning` | {'bool': 4243} |
| `memoryWatchPssKb` | {'int': 4243} |
| `picomPssKb` | {'int': 4243} |
| `playwrightServerPssKb` | {'int': 4243} |
| `playwrightWorkerPssKb` | {'int': 4243} |
| `sandHostPssKb` | {'int': 4243} |
| `sessionSyncPssKb` | {'int': 4243} |
| `storeFusePssKb` | {'int': 4243} |
| `supervisorPssKb` | {'int': 4243} |
| `systemdJournaldPssKb` | {'int': 4243} |
| `systemdOtherPssKb` | {'int': 4243} |
| `trustAnchorsPssKb` | {'int': 4243} |
| `uaGovernorPssKb` | {'int': 4243} |
| `unrecognizedNodeProcesses` | {'int': 4243} |
| `unrecognizedNodePssKb` | {'int': 4243} |
| `unrecognizedOtherPssKb` | {'int': 4243} |
| `webBotAuthPssKb` | {'int': 4243} |
| `websockifyPssKb` | {'int': 4243} |
| `windowRouterPssKb` | {'int': 4243} |
| `x11vncPssKb` | {'int': 4243} |
| `xfcePanelPssKb` | {'int': 4243} |
| `xfwm4PssKb` | {'int': 4243} |
| `xvfbPssKb` | {'int': 4243} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 905} |
| `kind` | {'str': 905} |
| `source` | {'str': 905} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4243 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
