# sandbox_telemetry_parse — 2027-01-01 14:24:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6297483 lines=9000
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4062 |
| `process_role_sample` | 4062 |
| `store_fuse_start` | 864 |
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
| `chromeBrowserPssKb` | {'int': 4062} |
| `chromeGpuPssKb` | {'int': 4062} |
| `chromeOtherPssKb` | {'int': 4062} |
| `chromeProcesses` | {'int': 4062} |
| `chromeProfiles` | {'int': 4062} |
| `chromeRendererMaxPssKb` | {'int': 4062} |
| `chromeRendererPssKb` | {'int': 4062} |
| `chromeRenderers` | {'int': 4062} |
| `chromeTabs` | {'int': 4062} |
| `chromeTabsProbedProfiles` | {'int': 4062} |
| `chromeUtilityPssKb` | {'int': 4062} |
| `desktopPssKb` | {'int': 4062} |
| `hostPssKb` | {'int': 4062} |
| `initMode` | {'str': 4062} |
| `kind` | {'str': 4062} |
| `memAvailableKb` | {'int': 4062} |
| `memTotalKb` | {'int': 4062} |
| `memoryTuning` | {'bool': 4062} |
| `otherPssKb` | {'int': 4062} |
| `processes` | {'int': 4062} |
| `pssFallbackProcesses` | {'int': 4062} |
| `pssShmemKb` | {'int': 4062} |
| `shmemKb` | {'int': 4062} |
| `systemdProcesses` | {'int': 4062} |
| `systemdPssKb` | {'int': 4062} |
| `tmpfsDevShmKb` | {'int': 4062} |
| `tmpfsOtherKb` | {'int': 4062} |
| `tmpfsRunKb` | {'int': 4062} |
| `tmpfsRunUserKb` | {'int': 4062} |
| `tmpfsTailnetKb` | {'int': 4062} |
| `tmpfsTotalUsedKb` | {'int': 4062} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4062} |
| `boundedLogPssKb` | {'int': 4062} |
| `boxNodeOtherPssKb` | {'int': 4062} |
| `boxSystemPssKb` | {'int': 4062} |
| `cookiePersistPssKb` | {'int': 4062} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4062} |
| `desktopOtherPssKb` | {'int': 4062} |
| `egressTunnelPssKb` | {'int': 4062} |
| `execDaemonPrimaryPssKb` | {'int': 4062} |
| `execDaemonWindowProcesses` | {'int': 4062} |
| `execDaemonWindowPssKb` | {'int': 4062} |
| `exitWatchPssKb` | {'int': 4062} |
| `kind` | {'str': 4062} |
| `memoryTuning` | {'bool': 4062} |
| `memoryWatchPssKb` | {'int': 4062} |
| `picomPssKb` | {'int': 4062} |
| `playwrightServerPssKb` | {'int': 4062} |
| `playwrightWorkerPssKb` | {'int': 4062} |
| `sandHostPssKb` | {'int': 4062} |
| `sessionSyncPssKb` | {'int': 4062} |
| `storeFusePssKb` | {'int': 4062} |
| `supervisorPssKb` | {'int': 4062} |
| `systemdJournaldPssKb` | {'int': 4062} |
| `systemdOtherPssKb` | {'int': 4062} |
| `trustAnchorsPssKb` | {'int': 4062} |
| `uaGovernorPssKb` | {'int': 4062} |
| `unrecognizedNodeProcesses` | {'int': 4062} |
| `unrecognizedNodePssKb` | {'int': 4062} |
| `unrecognizedOtherPssKb` | {'int': 4062} |
| `webBotAuthPssKb` | {'int': 4062} |
| `websockifyPssKb` | {'int': 4062} |
| `windowRouterPssKb` | {'int': 4062} |
| `x11vncPssKb` | {'int': 4062} |
| `xfcePanelPssKb` | {'int': 4062} |
| `xfwm4PssKb` | {'int': 4062} |
| `xvfbPssKb` | {'int': 4062} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 864} |
| `kind` | {'str': 864} |
| `source` | {'str': 864} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4062 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
