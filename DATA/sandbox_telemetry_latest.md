# sandbox_telemetry_parse — 2026-12-31 03:10:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4039951 lines=5751
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2607 |
| `process_role_sample` | 2607 |
| `store_fuse_start` | 525 |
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
| `chromeBrowserPssKb` | {'int': 2607} |
| `chromeGpuPssKb` | {'int': 2607} |
| `chromeOtherPssKb` | {'int': 2607} |
| `chromeProcesses` | {'int': 2607} |
| `chromeProfiles` | {'int': 2607} |
| `chromeRendererMaxPssKb` | {'int': 2607} |
| `chromeRendererPssKb` | {'int': 2607} |
| `chromeRenderers` | {'int': 2607} |
| `chromeTabs` | {'int': 2607} |
| `chromeTabsProbedProfiles` | {'int': 2607} |
| `chromeUtilityPssKb` | {'int': 2607} |
| `desktopPssKb` | {'int': 2607} |
| `hostPssKb` | {'int': 2607} |
| `initMode` | {'str': 2607} |
| `kind` | {'str': 2607} |
| `memAvailableKb` | {'int': 2607} |
| `memTotalKb` | {'int': 2607} |
| `memoryTuning` | {'bool': 2607} |
| `otherPssKb` | {'int': 2607} |
| `processes` | {'int': 2607} |
| `pssFallbackProcesses` | {'int': 2607} |
| `pssShmemKb` | {'int': 2607} |
| `shmemKb` | {'int': 2607} |
| `systemdProcesses` | {'int': 2607} |
| `systemdPssKb` | {'int': 2607} |
| `tmpfsDevShmKb` | {'int': 2607} |
| `tmpfsOtherKb` | {'int': 2607} |
| `tmpfsRunKb` | {'int': 2607} |
| `tmpfsRunUserKb` | {'int': 2607} |
| `tmpfsTailnetKb` | {'int': 2607} |
| `tmpfsTotalUsedKb` | {'int': 2607} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2607} |
| `boundedLogPssKb` | {'int': 2607} |
| `boxNodeOtherPssKb` | {'int': 2607} |
| `boxSystemPssKb` | {'int': 2607} |
| `cookiePersistPssKb` | {'int': 2607} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2607} |
| `desktopOtherPssKb` | {'int': 2607} |
| `egressTunnelPssKb` | {'int': 2607} |
| `execDaemonPrimaryPssKb` | {'int': 2607} |
| `execDaemonWindowProcesses` | {'int': 2607} |
| `execDaemonWindowPssKb` | {'int': 2607} |
| `exitWatchPssKb` | {'int': 2607} |
| `kind` | {'str': 2607} |
| `memoryTuning` | {'bool': 2607} |
| `memoryWatchPssKb` | {'int': 2607} |
| `picomPssKb` | {'int': 2607} |
| `playwrightServerPssKb` | {'int': 2607} |
| `playwrightWorkerPssKb` | {'int': 2607} |
| `sandHostPssKb` | {'int': 2607} |
| `sessionSyncPssKb` | {'int': 2607} |
| `storeFusePssKb` | {'int': 2607} |
| `supervisorPssKb` | {'int': 2607} |
| `systemdJournaldPssKb` | {'int': 2607} |
| `systemdOtherPssKb` | {'int': 2607} |
| `trustAnchorsPssKb` | {'int': 2607} |
| `uaGovernorPssKb` | {'int': 2607} |
| `unrecognizedNodeProcesses` | {'int': 2607} |
| `unrecognizedNodePssKb` | {'int': 2607} |
| `unrecognizedOtherPssKb` | {'int': 2607} |
| `webBotAuthPssKb` | {'int': 2607} |
| `websockifyPssKb` | {'int': 2607} |
| `windowRouterPssKb` | {'int': 2607} |
| `x11vncPssKb` | {'int': 2607} |
| `xfcePanelPssKb` | {'int': 2607} |
| `xfwm4PssKb` | {'int': 2607} |
| `xvfbPssKb` | {'int': 2607} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 525} |
| `kind` | {'str': 525} |
| `source` | {'str': 525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2607 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
