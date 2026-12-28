# sandbox_telemetry_parse — 2026-12-29 00:33:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=691952 lines=994
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 446 |
| `process_role_sample` | 446 |
| `store_fuse_start` | 94 |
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
| `chromeBrowserPssKb` | {'int': 446} |
| `chromeGpuPssKb` | {'int': 446} |
| `chromeOtherPssKb` | {'int': 446} |
| `chromeProcesses` | {'int': 446} |
| `chromeProfiles` | {'int': 446} |
| `chromeRendererMaxPssKb` | {'int': 446} |
| `chromeRendererPssKb` | {'int': 446} |
| `chromeRenderers` | {'int': 446} |
| `chromeTabs` | {'int': 446} |
| `chromeTabsProbedProfiles` | {'int': 446} |
| `chromeUtilityPssKb` | {'int': 446} |
| `desktopPssKb` | {'int': 446} |
| `hostPssKb` | {'int': 446} |
| `initMode` | {'str': 446} |
| `kind` | {'str': 446} |
| `memAvailableKb` | {'int': 446} |
| `memTotalKb` | {'int': 446} |
| `memoryTuning` | {'bool': 446} |
| `otherPssKb` | {'int': 446} |
| `processes` | {'int': 446} |
| `pssFallbackProcesses` | {'int': 446} |
| `pssShmemKb` | {'int': 446} |
| `shmemKb` | {'int': 446} |
| `systemdProcesses` | {'int': 446} |
| `systemdPssKb` | {'int': 446} |
| `tmpfsDevShmKb` | {'int': 446} |
| `tmpfsOtherKb` | {'int': 446} |
| `tmpfsRunKb` | {'int': 446} |
| `tmpfsRunUserKb` | {'int': 446} |
| `tmpfsTailnetKb` | {'int': 446} |
| `tmpfsTotalUsedKb` | {'int': 446} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 446} |
| `boundedLogPssKb` | {'int': 446} |
| `boxNodeOtherPssKb` | {'int': 446} |
| `boxSystemPssKb` | {'int': 446} |
| `cookiePersistPssKb` | {'int': 446} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 446} |
| `desktopOtherPssKb` | {'int': 446} |
| `egressTunnelPssKb` | {'int': 446} |
| `execDaemonPrimaryPssKb` | {'int': 446} |
| `execDaemonWindowProcesses` | {'int': 446} |
| `execDaemonWindowPssKb` | {'int': 446} |
| `exitWatchPssKb` | {'int': 446} |
| `kind` | {'str': 446} |
| `memoryTuning` | {'bool': 446} |
| `memoryWatchPssKb` | {'int': 446} |
| `picomPssKb` | {'int': 446} |
| `playwrightServerPssKb` | {'int': 446} |
| `playwrightWorkerPssKb` | {'int': 446} |
| `sandHostPssKb` | {'int': 446} |
| `sessionSyncPssKb` | {'int': 446} |
| `storeFusePssKb` | {'int': 446} |
| `supervisorPssKb` | {'int': 446} |
| `systemdJournaldPssKb` | {'int': 446} |
| `systemdOtherPssKb` | {'int': 446} |
| `trustAnchorsPssKb` | {'int': 446} |
| `uaGovernorPssKb` | {'int': 446} |
| `unrecognizedNodeProcesses` | {'int': 446} |
| `unrecognizedNodePssKb` | {'int': 446} |
| `unrecognizedOtherPssKb` | {'int': 446} |
| `webBotAuthPssKb` | {'int': 446} |
| `websockifyPssKb` | {'int': 446} |
| `windowRouterPssKb` | {'int': 446} |
| `x11vncPssKb` | {'int': 446} |
| `xfcePanelPssKb` | {'int': 446} |
| `xfwm4PssKb` | {'int': 446} |
| `xvfbPssKb` | {'int': 446} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 94} |
| `kind` | {'str': 94} |
| `source` | {'str': 94} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=446 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
