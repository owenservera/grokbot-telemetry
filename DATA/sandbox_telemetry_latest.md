# sandbox_telemetry_parse — 2026-12-30 13:16:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3147710 lines=4467
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2032 |
| `process_role_sample` | 2032 |
| `store_fuse_start` | 395 |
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
| `chromeBrowserPssKb` | {'int': 2032} |
| `chromeGpuPssKb` | {'int': 2032} |
| `chromeOtherPssKb` | {'int': 2032} |
| `chromeProcesses` | {'int': 2032} |
| `chromeProfiles` | {'int': 2032} |
| `chromeRendererMaxPssKb` | {'int': 2032} |
| `chromeRendererPssKb` | {'int': 2032} |
| `chromeRenderers` | {'int': 2032} |
| `chromeTabs` | {'int': 2032} |
| `chromeTabsProbedProfiles` | {'int': 2032} |
| `chromeUtilityPssKb` | {'int': 2032} |
| `desktopPssKb` | {'int': 2032} |
| `hostPssKb` | {'int': 2032} |
| `initMode` | {'str': 2032} |
| `kind` | {'str': 2032} |
| `memAvailableKb` | {'int': 2032} |
| `memTotalKb` | {'int': 2032} |
| `memoryTuning` | {'bool': 2032} |
| `otherPssKb` | {'int': 2032} |
| `processes` | {'int': 2032} |
| `pssFallbackProcesses` | {'int': 2032} |
| `pssShmemKb` | {'int': 2032} |
| `shmemKb` | {'int': 2032} |
| `systemdProcesses` | {'int': 2032} |
| `systemdPssKb` | {'int': 2032} |
| `tmpfsDevShmKb` | {'int': 2032} |
| `tmpfsOtherKb` | {'int': 2032} |
| `tmpfsRunKb` | {'int': 2032} |
| `tmpfsRunUserKb` | {'int': 2032} |
| `tmpfsTailnetKb` | {'int': 2032} |
| `tmpfsTotalUsedKb` | {'int': 2032} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2032} |
| `boundedLogPssKb` | {'int': 2032} |
| `boxNodeOtherPssKb` | {'int': 2032} |
| `boxSystemPssKb` | {'int': 2032} |
| `cookiePersistPssKb` | {'int': 2032} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2032} |
| `desktopOtherPssKb` | {'int': 2032} |
| `egressTunnelPssKb` | {'int': 2032} |
| `execDaemonPrimaryPssKb` | {'int': 2032} |
| `execDaemonWindowProcesses` | {'int': 2032} |
| `execDaemonWindowPssKb` | {'int': 2032} |
| `exitWatchPssKb` | {'int': 2032} |
| `kind` | {'str': 2032} |
| `memoryTuning` | {'bool': 2032} |
| `memoryWatchPssKb` | {'int': 2032} |
| `picomPssKb` | {'int': 2032} |
| `playwrightServerPssKb` | {'int': 2032} |
| `playwrightWorkerPssKb` | {'int': 2032} |
| `sandHostPssKb` | {'int': 2032} |
| `sessionSyncPssKb` | {'int': 2032} |
| `storeFusePssKb` | {'int': 2032} |
| `supervisorPssKb` | {'int': 2032} |
| `systemdJournaldPssKb` | {'int': 2032} |
| `systemdOtherPssKb` | {'int': 2032} |
| `trustAnchorsPssKb` | {'int': 2032} |
| `uaGovernorPssKb` | {'int': 2032} |
| `unrecognizedNodeProcesses` | {'int': 2032} |
| `unrecognizedNodePssKb` | {'int': 2032} |
| `unrecognizedOtherPssKb` | {'int': 2032} |
| `webBotAuthPssKb` | {'int': 2032} |
| `websockifyPssKb` | {'int': 2032} |
| `windowRouterPssKb` | {'int': 2032} |
| `x11vncPssKb` | {'int': 2032} |
| `xfcePanelPssKb` | {'int': 2032} |
| `xfwm4PssKb` | {'int': 2032} |
| `xvfbPssKb` | {'int': 2032} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 395} |
| `kind` | {'str': 395} |
| `source` | {'str': 395} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2032 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
