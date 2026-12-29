# sandbox_telemetry_parse — 2026-12-29 01:59:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=798684 lines=1141
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 515 |
| `process_role_sample` | 515 |
| `store_fuse_start` | 103 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 515} |
| `chromeGpuPssKb` | {'int': 515} |
| `chromeOtherPssKb` | {'int': 515} |
| `chromeProcesses` | {'int': 515} |
| `chromeProfiles` | {'int': 515} |
| `chromeRendererMaxPssKb` | {'int': 515} |
| `chromeRendererPssKb` | {'int': 515} |
| `chromeRenderers` | {'int': 515} |
| `chromeTabs` | {'int': 515} |
| `chromeTabsProbedProfiles` | {'int': 515} |
| `chromeUtilityPssKb` | {'int': 515} |
| `desktopPssKb` | {'int': 515} |
| `hostPssKb` | {'int': 515} |
| `initMode` | {'str': 515} |
| `kind` | {'str': 515} |
| `memAvailableKb` | {'int': 515} |
| `memTotalKb` | {'int': 515} |
| `memoryTuning` | {'bool': 515} |
| `otherPssKb` | {'int': 515} |
| `processes` | {'int': 515} |
| `pssFallbackProcesses` | {'int': 515} |
| `pssShmemKb` | {'int': 515} |
| `shmemKb` | {'int': 515} |
| `systemdProcesses` | {'int': 515} |
| `systemdPssKb` | {'int': 515} |
| `tmpfsDevShmKb` | {'int': 515} |
| `tmpfsOtherKb` | {'int': 515} |
| `tmpfsRunKb` | {'int': 515} |
| `tmpfsRunUserKb` | {'int': 515} |
| `tmpfsTailnetKb` | {'int': 515} |
| `tmpfsTotalUsedKb` | {'int': 515} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 515} |
| `boundedLogPssKb` | {'int': 515} |
| `boxNodeOtherPssKb` | {'int': 515} |
| `boxSystemPssKb` | {'int': 515} |
| `cookiePersistPssKb` | {'int': 515} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 515} |
| `desktopOtherPssKb` | {'int': 515} |
| `egressTunnelPssKb` | {'int': 515} |
| `execDaemonPrimaryPssKb` | {'int': 515} |
| `execDaemonWindowProcesses` | {'int': 515} |
| `execDaemonWindowPssKb` | {'int': 515} |
| `exitWatchPssKb` | {'int': 515} |
| `kind` | {'str': 515} |
| `memoryTuning` | {'bool': 515} |
| `memoryWatchPssKb` | {'int': 515} |
| `picomPssKb` | {'int': 515} |
| `playwrightServerPssKb` | {'int': 515} |
| `playwrightWorkerPssKb` | {'int': 515} |
| `sandHostPssKb` | {'int': 515} |
| `sessionSyncPssKb` | {'int': 515} |
| `storeFusePssKb` | {'int': 515} |
| `supervisorPssKb` | {'int': 515} |
| `systemdJournaldPssKb` | {'int': 515} |
| `systemdOtherPssKb` | {'int': 515} |
| `trustAnchorsPssKb` | {'int': 515} |
| `uaGovernorPssKb` | {'int': 515} |
| `unrecognizedNodeProcesses` | {'int': 515} |
| `unrecognizedNodePssKb` | {'int': 515} |
| `unrecognizedOtherPssKb` | {'int': 515} |
| `webBotAuthPssKb` | {'int': 515} |
| `websockifyPssKb` | {'int': 515} |
| `windowRouterPssKb` | {'int': 515} |
| `x11vncPssKb` | {'int': 515} |
| `xfcePanelPssKb` | {'int': 515} |
| `xfwm4PssKb` | {'int': 515} |
| `xvfbPssKb` | {'int': 515} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 103} |
| `kind` | {'str': 103} |
| `source` | {'str': 103} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=515 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
