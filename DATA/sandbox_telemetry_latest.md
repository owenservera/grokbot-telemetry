# sandbox_telemetry_parse — 2026-12-30 11:01:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2991287 lines=4246
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1931 |
| `process_role_sample` | 1931 |
| `store_fuse_start` | 376 |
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
| `chromeBrowserPssKb` | {'int': 1931} |
| `chromeGpuPssKb` | {'int': 1931} |
| `chromeOtherPssKb` | {'int': 1931} |
| `chromeProcesses` | {'int': 1931} |
| `chromeProfiles` | {'int': 1931} |
| `chromeRendererMaxPssKb` | {'int': 1931} |
| `chromeRendererPssKb` | {'int': 1931} |
| `chromeRenderers` | {'int': 1931} |
| `chromeTabs` | {'int': 1931} |
| `chromeTabsProbedProfiles` | {'int': 1931} |
| `chromeUtilityPssKb` | {'int': 1931} |
| `desktopPssKb` | {'int': 1931} |
| `hostPssKb` | {'int': 1931} |
| `initMode` | {'str': 1931} |
| `kind` | {'str': 1931} |
| `memAvailableKb` | {'int': 1931} |
| `memTotalKb` | {'int': 1931} |
| `memoryTuning` | {'bool': 1931} |
| `otherPssKb` | {'int': 1931} |
| `processes` | {'int': 1931} |
| `pssFallbackProcesses` | {'int': 1931} |
| `pssShmemKb` | {'int': 1931} |
| `shmemKb` | {'int': 1931} |
| `systemdProcesses` | {'int': 1931} |
| `systemdPssKb` | {'int': 1931} |
| `tmpfsDevShmKb` | {'int': 1931} |
| `tmpfsOtherKb` | {'int': 1931} |
| `tmpfsRunKb` | {'int': 1931} |
| `tmpfsRunUserKb` | {'int': 1931} |
| `tmpfsTailnetKb` | {'int': 1931} |
| `tmpfsTotalUsedKb` | {'int': 1931} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1931} |
| `boundedLogPssKb` | {'int': 1931} |
| `boxNodeOtherPssKb` | {'int': 1931} |
| `boxSystemPssKb` | {'int': 1931} |
| `cookiePersistPssKb` | {'int': 1931} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1931} |
| `desktopOtherPssKb` | {'int': 1931} |
| `egressTunnelPssKb` | {'int': 1931} |
| `execDaemonPrimaryPssKb` | {'int': 1931} |
| `execDaemonWindowProcesses` | {'int': 1931} |
| `execDaemonWindowPssKb` | {'int': 1931} |
| `exitWatchPssKb` | {'int': 1931} |
| `kind` | {'str': 1931} |
| `memoryTuning` | {'bool': 1931} |
| `memoryWatchPssKb` | {'int': 1931} |
| `picomPssKb` | {'int': 1931} |
| `playwrightServerPssKb` | {'int': 1931} |
| `playwrightWorkerPssKb` | {'int': 1931} |
| `sandHostPssKb` | {'int': 1931} |
| `sessionSyncPssKb` | {'int': 1931} |
| `storeFusePssKb` | {'int': 1931} |
| `supervisorPssKb` | {'int': 1931} |
| `systemdJournaldPssKb` | {'int': 1931} |
| `systemdOtherPssKb` | {'int': 1931} |
| `trustAnchorsPssKb` | {'int': 1931} |
| `uaGovernorPssKb` | {'int': 1931} |
| `unrecognizedNodeProcesses` | {'int': 1931} |
| `unrecognizedNodePssKb` | {'int': 1931} |
| `unrecognizedOtherPssKb` | {'int': 1931} |
| `webBotAuthPssKb` | {'int': 1931} |
| `websockifyPssKb` | {'int': 1931} |
| `windowRouterPssKb` | {'int': 1931} |
| `x11vncPssKb` | {'int': 1931} |
| `xfcePanelPssKb` | {'int': 1931} |
| `xfwm4PssKb` | {'int': 1931} |
| `xvfbPssKb` | {'int': 1931} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 376} |
| `kind` | {'str': 376} |
| `source` | {'str': 376} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1931 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
