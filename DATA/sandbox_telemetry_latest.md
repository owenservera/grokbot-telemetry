# sandbox_telemetry_parse — 2026-12-29 19:54:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1987755 lines=2825
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1283 |
| `process_role_sample` | 1283 |
| `store_fuse_start` | 251 |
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
| `chromeBrowserPssKb` | {'int': 1283} |
| `chromeGpuPssKb` | {'int': 1283} |
| `chromeOtherPssKb` | {'int': 1283} |
| `chromeProcesses` | {'int': 1283} |
| `chromeProfiles` | {'int': 1283} |
| `chromeRendererMaxPssKb` | {'int': 1283} |
| `chromeRendererPssKb` | {'int': 1283} |
| `chromeRenderers` | {'int': 1283} |
| `chromeTabs` | {'int': 1283} |
| `chromeTabsProbedProfiles` | {'int': 1283} |
| `chromeUtilityPssKb` | {'int': 1283} |
| `desktopPssKb` | {'int': 1283} |
| `hostPssKb` | {'int': 1283} |
| `initMode` | {'str': 1283} |
| `kind` | {'str': 1283} |
| `memAvailableKb` | {'int': 1283} |
| `memTotalKb` | {'int': 1283} |
| `memoryTuning` | {'bool': 1283} |
| `otherPssKb` | {'int': 1283} |
| `processes` | {'int': 1283} |
| `pssFallbackProcesses` | {'int': 1283} |
| `pssShmemKb` | {'int': 1283} |
| `shmemKb` | {'int': 1283} |
| `systemdProcesses` | {'int': 1283} |
| `systemdPssKb` | {'int': 1283} |
| `tmpfsDevShmKb` | {'int': 1283} |
| `tmpfsOtherKb` | {'int': 1283} |
| `tmpfsRunKb` | {'int': 1283} |
| `tmpfsRunUserKb` | {'int': 1283} |
| `tmpfsTailnetKb` | {'int': 1283} |
| `tmpfsTotalUsedKb` | {'int': 1283} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1283} |
| `boundedLogPssKb` | {'int': 1283} |
| `boxNodeOtherPssKb` | {'int': 1283} |
| `boxSystemPssKb` | {'int': 1283} |
| `cookiePersistPssKb` | {'int': 1283} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1283} |
| `desktopOtherPssKb` | {'int': 1283} |
| `egressTunnelPssKb` | {'int': 1283} |
| `execDaemonPrimaryPssKb` | {'int': 1283} |
| `execDaemonWindowProcesses` | {'int': 1283} |
| `execDaemonWindowPssKb` | {'int': 1283} |
| `exitWatchPssKb` | {'int': 1283} |
| `kind` | {'str': 1283} |
| `memoryTuning` | {'bool': 1283} |
| `memoryWatchPssKb` | {'int': 1283} |
| `picomPssKb` | {'int': 1283} |
| `playwrightServerPssKb` | {'int': 1283} |
| `playwrightWorkerPssKb` | {'int': 1283} |
| `sandHostPssKb` | {'int': 1283} |
| `sessionSyncPssKb` | {'int': 1283} |
| `storeFusePssKb` | {'int': 1283} |
| `supervisorPssKb` | {'int': 1283} |
| `systemdJournaldPssKb` | {'int': 1283} |
| `systemdOtherPssKb` | {'int': 1283} |
| `trustAnchorsPssKb` | {'int': 1283} |
| `uaGovernorPssKb` | {'int': 1283} |
| `unrecognizedNodeProcesses` | {'int': 1283} |
| `unrecognizedNodePssKb` | {'int': 1283} |
| `unrecognizedOtherPssKb` | {'int': 1283} |
| `webBotAuthPssKb` | {'int': 1283} |
| `websockifyPssKb` | {'int': 1283} |
| `windowRouterPssKb` | {'int': 1283} |
| `x11vncPssKb` | {'int': 1283} |
| `xfcePanelPssKb` | {'int': 1283} |
| `xfwm4PssKb` | {'int': 1283} |
| `xvfbPssKb` | {'int': 1283} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 251} |
| `kind` | {'str': 251} |
| `source` | {'str': 251} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1283 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
