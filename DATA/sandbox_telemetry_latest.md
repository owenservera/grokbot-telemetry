# sandbox_telemetry_parse — 2027-01-01 02:34:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5543068 lines=7910
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3576 |
| `process_role_sample` | 3576 |
| `store_fuse_start` | 746 |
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
| `chromeBrowserPssKb` | {'int': 3576} |
| `chromeGpuPssKb` | {'int': 3576} |
| `chromeOtherPssKb` | {'int': 3576} |
| `chromeProcesses` | {'int': 3576} |
| `chromeProfiles` | {'int': 3576} |
| `chromeRendererMaxPssKb` | {'int': 3576} |
| `chromeRendererPssKb` | {'int': 3576} |
| `chromeRenderers` | {'int': 3576} |
| `chromeTabs` | {'int': 3576} |
| `chromeTabsProbedProfiles` | {'int': 3576} |
| `chromeUtilityPssKb` | {'int': 3576} |
| `desktopPssKb` | {'int': 3576} |
| `hostPssKb` | {'int': 3576} |
| `initMode` | {'str': 3576} |
| `kind` | {'str': 3576} |
| `memAvailableKb` | {'int': 3576} |
| `memTotalKb` | {'int': 3576} |
| `memoryTuning` | {'bool': 3576} |
| `otherPssKb` | {'int': 3576} |
| `processes` | {'int': 3576} |
| `pssFallbackProcesses` | {'int': 3576} |
| `pssShmemKb` | {'int': 3576} |
| `shmemKb` | {'int': 3576} |
| `systemdProcesses` | {'int': 3576} |
| `systemdPssKb` | {'int': 3576} |
| `tmpfsDevShmKb` | {'int': 3576} |
| `tmpfsOtherKb` | {'int': 3576} |
| `tmpfsRunKb` | {'int': 3576} |
| `tmpfsRunUserKb` | {'int': 3576} |
| `tmpfsTailnetKb` | {'int': 3576} |
| `tmpfsTotalUsedKb` | {'int': 3576} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3576} |
| `boundedLogPssKb` | {'int': 3576} |
| `boxNodeOtherPssKb` | {'int': 3576} |
| `boxSystemPssKb` | {'int': 3576} |
| `cookiePersistPssKb` | {'int': 3576} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3576} |
| `desktopOtherPssKb` | {'int': 3576} |
| `egressTunnelPssKb` | {'int': 3576} |
| `execDaemonPrimaryPssKb` | {'int': 3576} |
| `execDaemonWindowProcesses` | {'int': 3576} |
| `execDaemonWindowPssKb` | {'int': 3576} |
| `exitWatchPssKb` | {'int': 3576} |
| `kind` | {'str': 3576} |
| `memoryTuning` | {'bool': 3576} |
| `memoryWatchPssKb` | {'int': 3576} |
| `picomPssKb` | {'int': 3576} |
| `playwrightServerPssKb` | {'int': 3576} |
| `playwrightWorkerPssKb` | {'int': 3576} |
| `sandHostPssKb` | {'int': 3576} |
| `sessionSyncPssKb` | {'int': 3576} |
| `storeFusePssKb` | {'int': 3576} |
| `supervisorPssKb` | {'int': 3576} |
| `systemdJournaldPssKb` | {'int': 3576} |
| `systemdOtherPssKb` | {'int': 3576} |
| `trustAnchorsPssKb` | {'int': 3576} |
| `uaGovernorPssKb` | {'int': 3576} |
| `unrecognizedNodeProcesses` | {'int': 3576} |
| `unrecognizedNodePssKb` | {'int': 3576} |
| `unrecognizedOtherPssKb` | {'int': 3576} |
| `webBotAuthPssKb` | {'int': 3576} |
| `websockifyPssKb` | {'int': 3576} |
| `windowRouterPssKb` | {'int': 3576} |
| `x11vncPssKb` | {'int': 3576} |
| `xfcePanelPssKb` | {'int': 3576} |
| `xfwm4PssKb` | {'int': 3576} |
| `xvfbPssKb` | {'int': 3576} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 746} |
| `kind` | {'str': 746} |
| `source` | {'str': 746} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3576 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
