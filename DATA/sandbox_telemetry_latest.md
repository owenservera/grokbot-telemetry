# sandbox_telemetry_parse — 2027-01-01 01:26:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5473067 lines=7807
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3531 |
| `process_role_sample` | 3531 |
| `store_fuse_start` | 733 |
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
| `chromeBrowserPssKb` | {'int': 3531} |
| `chromeGpuPssKb` | {'int': 3531} |
| `chromeOtherPssKb` | {'int': 3531} |
| `chromeProcesses` | {'int': 3531} |
| `chromeProfiles` | {'int': 3531} |
| `chromeRendererMaxPssKb` | {'int': 3531} |
| `chromeRendererPssKb` | {'int': 3531} |
| `chromeRenderers` | {'int': 3531} |
| `chromeTabs` | {'int': 3531} |
| `chromeTabsProbedProfiles` | {'int': 3531} |
| `chromeUtilityPssKb` | {'int': 3531} |
| `desktopPssKb` | {'int': 3531} |
| `hostPssKb` | {'int': 3531} |
| `initMode` | {'str': 3531} |
| `kind` | {'str': 3531} |
| `memAvailableKb` | {'int': 3531} |
| `memTotalKb` | {'int': 3531} |
| `memoryTuning` | {'bool': 3531} |
| `otherPssKb` | {'int': 3531} |
| `processes` | {'int': 3531} |
| `pssFallbackProcesses` | {'int': 3531} |
| `pssShmemKb` | {'int': 3531} |
| `shmemKb` | {'int': 3531} |
| `systemdProcesses` | {'int': 3531} |
| `systemdPssKb` | {'int': 3531} |
| `tmpfsDevShmKb` | {'int': 3531} |
| `tmpfsOtherKb` | {'int': 3531} |
| `tmpfsRunKb` | {'int': 3531} |
| `tmpfsRunUserKb` | {'int': 3531} |
| `tmpfsTailnetKb` | {'int': 3531} |
| `tmpfsTotalUsedKb` | {'int': 3531} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3531} |
| `boundedLogPssKb` | {'int': 3531} |
| `boxNodeOtherPssKb` | {'int': 3531} |
| `boxSystemPssKb` | {'int': 3531} |
| `cookiePersistPssKb` | {'int': 3531} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3531} |
| `desktopOtherPssKb` | {'int': 3531} |
| `egressTunnelPssKb` | {'int': 3531} |
| `execDaemonPrimaryPssKb` | {'int': 3531} |
| `execDaemonWindowProcesses` | {'int': 3531} |
| `execDaemonWindowPssKb` | {'int': 3531} |
| `exitWatchPssKb` | {'int': 3531} |
| `kind` | {'str': 3531} |
| `memoryTuning` | {'bool': 3531} |
| `memoryWatchPssKb` | {'int': 3531} |
| `picomPssKb` | {'int': 3531} |
| `playwrightServerPssKb` | {'int': 3531} |
| `playwrightWorkerPssKb` | {'int': 3531} |
| `sandHostPssKb` | {'int': 3531} |
| `sessionSyncPssKb` | {'int': 3531} |
| `storeFusePssKb` | {'int': 3531} |
| `supervisorPssKb` | {'int': 3531} |
| `systemdJournaldPssKb` | {'int': 3531} |
| `systemdOtherPssKb` | {'int': 3531} |
| `trustAnchorsPssKb` | {'int': 3531} |
| `uaGovernorPssKb` | {'int': 3531} |
| `unrecognizedNodeProcesses` | {'int': 3531} |
| `unrecognizedNodePssKb` | {'int': 3531} |
| `unrecognizedOtherPssKb` | {'int': 3531} |
| `webBotAuthPssKb` | {'int': 3531} |
| `websockifyPssKb` | {'int': 3531} |
| `windowRouterPssKb` | {'int': 3531} |
| `x11vncPssKb` | {'int': 3531} |
| `xfcePanelPssKb` | {'int': 3531} |
| `xfwm4PssKb` | {'int': 3531} |
| `xvfbPssKb` | {'int': 3531} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 733} |
| `kind` | {'str': 733} |
| `source` | {'str': 733} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3531 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
