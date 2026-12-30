# sandbox_telemetry_parse — 2026-12-30 08:34:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2837763 lines=4026
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1832 |
| `process_role_sample` | 1832 |
| `store_fuse_start` | 354 |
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
| `chromeBrowserPssKb` | {'int': 1832} |
| `chromeGpuPssKb` | {'int': 1832} |
| `chromeOtherPssKb` | {'int': 1832} |
| `chromeProcesses` | {'int': 1832} |
| `chromeProfiles` | {'int': 1832} |
| `chromeRendererMaxPssKb` | {'int': 1832} |
| `chromeRendererPssKb` | {'int': 1832} |
| `chromeRenderers` | {'int': 1832} |
| `chromeTabs` | {'int': 1832} |
| `chromeTabsProbedProfiles` | {'int': 1832} |
| `chromeUtilityPssKb` | {'int': 1832} |
| `desktopPssKb` | {'int': 1832} |
| `hostPssKb` | {'int': 1832} |
| `initMode` | {'str': 1832} |
| `kind` | {'str': 1832} |
| `memAvailableKb` | {'int': 1832} |
| `memTotalKb` | {'int': 1832} |
| `memoryTuning` | {'bool': 1832} |
| `otherPssKb` | {'int': 1832} |
| `processes` | {'int': 1832} |
| `pssFallbackProcesses` | {'int': 1832} |
| `pssShmemKb` | {'int': 1832} |
| `shmemKb` | {'int': 1832} |
| `systemdProcesses` | {'int': 1832} |
| `systemdPssKb` | {'int': 1832} |
| `tmpfsDevShmKb` | {'int': 1832} |
| `tmpfsOtherKb` | {'int': 1832} |
| `tmpfsRunKb` | {'int': 1832} |
| `tmpfsRunUserKb` | {'int': 1832} |
| `tmpfsTailnetKb` | {'int': 1832} |
| `tmpfsTotalUsedKb` | {'int': 1832} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1832} |
| `boundedLogPssKb` | {'int': 1832} |
| `boxNodeOtherPssKb` | {'int': 1832} |
| `boxSystemPssKb` | {'int': 1832} |
| `cookiePersistPssKb` | {'int': 1832} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1832} |
| `desktopOtherPssKb` | {'int': 1832} |
| `egressTunnelPssKb` | {'int': 1832} |
| `execDaemonPrimaryPssKb` | {'int': 1832} |
| `execDaemonWindowProcesses` | {'int': 1832} |
| `execDaemonWindowPssKb` | {'int': 1832} |
| `exitWatchPssKb` | {'int': 1832} |
| `kind` | {'str': 1832} |
| `memoryTuning` | {'bool': 1832} |
| `memoryWatchPssKb` | {'int': 1832} |
| `picomPssKb` | {'int': 1832} |
| `playwrightServerPssKb` | {'int': 1832} |
| `playwrightWorkerPssKb` | {'int': 1832} |
| `sandHostPssKb` | {'int': 1832} |
| `sessionSyncPssKb` | {'int': 1832} |
| `storeFusePssKb` | {'int': 1832} |
| `supervisorPssKb` | {'int': 1832} |
| `systemdJournaldPssKb` | {'int': 1832} |
| `systemdOtherPssKb` | {'int': 1832} |
| `trustAnchorsPssKb` | {'int': 1832} |
| `uaGovernorPssKb` | {'int': 1832} |
| `unrecognizedNodeProcesses` | {'int': 1832} |
| `unrecognizedNodePssKb` | {'int': 1832} |
| `unrecognizedOtherPssKb` | {'int': 1832} |
| `webBotAuthPssKb` | {'int': 1832} |
| `websockifyPssKb` | {'int': 1832} |
| `windowRouterPssKb` | {'int': 1832} |
| `x11vncPssKb` | {'int': 1832} |
| `xfcePanelPssKb` | {'int': 1832} |
| `xfwm4PssKb` | {'int': 1832} |
| `xvfbPssKb` | {'int': 1832} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 354} |
| `kind` | {'str': 354} |
| `source` | {'str': 354} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1832 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
