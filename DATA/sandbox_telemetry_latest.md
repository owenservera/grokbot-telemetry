# sandbox_telemetry_parse — 2026-12-29 05:09:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1014089 lines=1448
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 654 |
| `process_role_sample` | 654 |
| `store_fuse_start` | 132 |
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
| `chromeBrowserPssKb` | {'int': 654} |
| `chromeGpuPssKb` | {'int': 654} |
| `chromeOtherPssKb` | {'int': 654} |
| `chromeProcesses` | {'int': 654} |
| `chromeProfiles` | {'int': 654} |
| `chromeRendererMaxPssKb` | {'int': 654} |
| `chromeRendererPssKb` | {'int': 654} |
| `chromeRenderers` | {'int': 654} |
| `chromeTabs` | {'int': 654} |
| `chromeTabsProbedProfiles` | {'int': 654} |
| `chromeUtilityPssKb` | {'int': 654} |
| `desktopPssKb` | {'int': 654} |
| `hostPssKb` | {'int': 654} |
| `initMode` | {'str': 654} |
| `kind` | {'str': 654} |
| `memAvailableKb` | {'int': 654} |
| `memTotalKb` | {'int': 654} |
| `memoryTuning` | {'bool': 654} |
| `otherPssKb` | {'int': 654} |
| `processes` | {'int': 654} |
| `pssFallbackProcesses` | {'int': 654} |
| `pssShmemKb` | {'int': 654} |
| `shmemKb` | {'int': 654} |
| `systemdProcesses` | {'int': 654} |
| `systemdPssKb` | {'int': 654} |
| `tmpfsDevShmKb` | {'int': 654} |
| `tmpfsOtherKb` | {'int': 654} |
| `tmpfsRunKb` | {'int': 654} |
| `tmpfsRunUserKb` | {'int': 654} |
| `tmpfsTailnetKb` | {'int': 654} |
| `tmpfsTotalUsedKb` | {'int': 654} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 654} |
| `boundedLogPssKb` | {'int': 654} |
| `boxNodeOtherPssKb` | {'int': 654} |
| `boxSystemPssKb` | {'int': 654} |
| `cookiePersistPssKb` | {'int': 654} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 654} |
| `desktopOtherPssKb` | {'int': 654} |
| `egressTunnelPssKb` | {'int': 654} |
| `execDaemonPrimaryPssKb` | {'int': 654} |
| `execDaemonWindowProcesses` | {'int': 654} |
| `execDaemonWindowPssKb` | {'int': 654} |
| `exitWatchPssKb` | {'int': 654} |
| `kind` | {'str': 654} |
| `memoryTuning` | {'bool': 654} |
| `memoryWatchPssKb` | {'int': 654} |
| `picomPssKb` | {'int': 654} |
| `playwrightServerPssKb` | {'int': 654} |
| `playwrightWorkerPssKb` | {'int': 654} |
| `sandHostPssKb` | {'int': 654} |
| `sessionSyncPssKb` | {'int': 654} |
| `storeFusePssKb` | {'int': 654} |
| `supervisorPssKb` | {'int': 654} |
| `systemdJournaldPssKb` | {'int': 654} |
| `systemdOtherPssKb` | {'int': 654} |
| `trustAnchorsPssKb` | {'int': 654} |
| `uaGovernorPssKb` | {'int': 654} |
| `unrecognizedNodeProcesses` | {'int': 654} |
| `unrecognizedNodePssKb` | {'int': 654} |
| `unrecognizedOtherPssKb` | {'int': 654} |
| `webBotAuthPssKb` | {'int': 654} |
| `websockifyPssKb` | {'int': 654} |
| `windowRouterPssKb` | {'int': 654} |
| `x11vncPssKb` | {'int': 654} |
| `xfcePanelPssKb` | {'int': 654} |
| `xfwm4PssKb` | {'int': 654} |
| `xvfbPssKb` | {'int': 654} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 132} |
| `kind` | {'str': 132} |
| `source` | {'str': 132} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=654 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
