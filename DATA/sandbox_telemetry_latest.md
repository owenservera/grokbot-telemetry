# sandbox_telemetry_parse — 2026-12-29 18:16:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1870371 lines=2663
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1207 |
| `process_role_sample` | 1207 |
| `store_fuse_start` | 241 |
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
| `chromeBrowserPssKb` | {'int': 1207} |
| `chromeGpuPssKb` | {'int': 1207} |
| `chromeOtherPssKb` | {'int': 1207} |
| `chromeProcesses` | {'int': 1207} |
| `chromeProfiles` | {'int': 1207} |
| `chromeRendererMaxPssKb` | {'int': 1207} |
| `chromeRendererPssKb` | {'int': 1207} |
| `chromeRenderers` | {'int': 1207} |
| `chromeTabs` | {'int': 1207} |
| `chromeTabsProbedProfiles` | {'int': 1207} |
| `chromeUtilityPssKb` | {'int': 1207} |
| `desktopPssKb` | {'int': 1207} |
| `hostPssKb` | {'int': 1207} |
| `initMode` | {'str': 1207} |
| `kind` | {'str': 1207} |
| `memAvailableKb` | {'int': 1207} |
| `memTotalKb` | {'int': 1207} |
| `memoryTuning` | {'bool': 1207} |
| `otherPssKb` | {'int': 1207} |
| `processes` | {'int': 1207} |
| `pssFallbackProcesses` | {'int': 1207} |
| `pssShmemKb` | {'int': 1207} |
| `shmemKb` | {'int': 1207} |
| `systemdProcesses` | {'int': 1207} |
| `systemdPssKb` | {'int': 1207} |
| `tmpfsDevShmKb` | {'int': 1207} |
| `tmpfsOtherKb` | {'int': 1207} |
| `tmpfsRunKb` | {'int': 1207} |
| `tmpfsRunUserKb` | {'int': 1207} |
| `tmpfsTailnetKb` | {'int': 1207} |
| `tmpfsTotalUsedKb` | {'int': 1207} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1207} |
| `boundedLogPssKb` | {'int': 1207} |
| `boxNodeOtherPssKb` | {'int': 1207} |
| `boxSystemPssKb` | {'int': 1207} |
| `cookiePersistPssKb` | {'int': 1207} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1207} |
| `desktopOtherPssKb` | {'int': 1207} |
| `egressTunnelPssKb` | {'int': 1207} |
| `execDaemonPrimaryPssKb` | {'int': 1207} |
| `execDaemonWindowProcesses` | {'int': 1207} |
| `execDaemonWindowPssKb` | {'int': 1207} |
| `exitWatchPssKb` | {'int': 1207} |
| `kind` | {'str': 1207} |
| `memoryTuning` | {'bool': 1207} |
| `memoryWatchPssKb` | {'int': 1207} |
| `picomPssKb` | {'int': 1207} |
| `playwrightServerPssKb` | {'int': 1207} |
| `playwrightWorkerPssKb` | {'int': 1207} |
| `sandHostPssKb` | {'int': 1207} |
| `sessionSyncPssKb` | {'int': 1207} |
| `storeFusePssKb` | {'int': 1207} |
| `supervisorPssKb` | {'int': 1207} |
| `systemdJournaldPssKb` | {'int': 1207} |
| `systemdOtherPssKb` | {'int': 1207} |
| `trustAnchorsPssKb` | {'int': 1207} |
| `uaGovernorPssKb` | {'int': 1207} |
| `unrecognizedNodeProcesses` | {'int': 1207} |
| `unrecognizedNodePssKb` | {'int': 1207} |
| `unrecognizedOtherPssKb` | {'int': 1207} |
| `webBotAuthPssKb` | {'int': 1207} |
| `websockifyPssKb` | {'int': 1207} |
| `windowRouterPssKb` | {'int': 1207} |
| `x11vncPssKb` | {'int': 1207} |
| `xfcePanelPssKb` | {'int': 1207} |
| `xfwm4PssKb` | {'int': 1207} |
| `xvfbPssKb` | {'int': 1207} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 241} |
| `kind` | {'str': 241} |
| `source` | {'str': 241} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1207 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
