# sandbox_telemetry_parse — 2026-12-31 06:57:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4296751 lines=6111
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2773 |
| `process_role_sample` | 2773 |
| `store_fuse_start` | 553 |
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
| `chromeBrowserPssKb` | {'int': 2773} |
| `chromeGpuPssKb` | {'int': 2773} |
| `chromeOtherPssKb` | {'int': 2773} |
| `chromeProcesses` | {'int': 2773} |
| `chromeProfiles` | {'int': 2773} |
| `chromeRendererMaxPssKb` | {'int': 2773} |
| `chromeRendererPssKb` | {'int': 2773} |
| `chromeRenderers` | {'int': 2773} |
| `chromeTabs` | {'int': 2773} |
| `chromeTabsProbedProfiles` | {'int': 2773} |
| `chromeUtilityPssKb` | {'int': 2773} |
| `desktopPssKb` | {'int': 2773} |
| `hostPssKb` | {'int': 2773} |
| `initMode` | {'str': 2773} |
| `kind` | {'str': 2773} |
| `memAvailableKb` | {'int': 2773} |
| `memTotalKb` | {'int': 2773} |
| `memoryTuning` | {'bool': 2773} |
| `otherPssKb` | {'int': 2773} |
| `processes` | {'int': 2773} |
| `pssFallbackProcesses` | {'int': 2773} |
| `pssShmemKb` | {'int': 2773} |
| `shmemKb` | {'int': 2773} |
| `systemdProcesses` | {'int': 2773} |
| `systemdPssKb` | {'int': 2773} |
| `tmpfsDevShmKb` | {'int': 2773} |
| `tmpfsOtherKb` | {'int': 2773} |
| `tmpfsRunKb` | {'int': 2773} |
| `tmpfsRunUserKb` | {'int': 2773} |
| `tmpfsTailnetKb` | {'int': 2773} |
| `tmpfsTotalUsedKb` | {'int': 2773} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2773} |
| `boundedLogPssKb` | {'int': 2773} |
| `boxNodeOtherPssKb` | {'int': 2773} |
| `boxSystemPssKb` | {'int': 2773} |
| `cookiePersistPssKb` | {'int': 2773} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2773} |
| `desktopOtherPssKb` | {'int': 2773} |
| `egressTunnelPssKb` | {'int': 2773} |
| `execDaemonPrimaryPssKb` | {'int': 2773} |
| `execDaemonWindowProcesses` | {'int': 2773} |
| `execDaemonWindowPssKb` | {'int': 2773} |
| `exitWatchPssKb` | {'int': 2773} |
| `kind` | {'str': 2773} |
| `memoryTuning` | {'bool': 2773} |
| `memoryWatchPssKb` | {'int': 2773} |
| `picomPssKb` | {'int': 2773} |
| `playwrightServerPssKb` | {'int': 2773} |
| `playwrightWorkerPssKb` | {'int': 2773} |
| `sandHostPssKb` | {'int': 2773} |
| `sessionSyncPssKb` | {'int': 2773} |
| `storeFusePssKb` | {'int': 2773} |
| `supervisorPssKb` | {'int': 2773} |
| `systemdJournaldPssKb` | {'int': 2773} |
| `systemdOtherPssKb` | {'int': 2773} |
| `trustAnchorsPssKb` | {'int': 2773} |
| `uaGovernorPssKb` | {'int': 2773} |
| `unrecognizedNodeProcesses` | {'int': 2773} |
| `unrecognizedNodePssKb` | {'int': 2773} |
| `unrecognizedOtherPssKb` | {'int': 2773} |
| `webBotAuthPssKb` | {'int': 2773} |
| `websockifyPssKb` | {'int': 2773} |
| `windowRouterPssKb` | {'int': 2773} |
| `x11vncPssKb` | {'int': 2773} |
| `xfcePanelPssKb` | {'int': 2773} |
| `xfwm4PssKb` | {'int': 2773} |
| `xvfbPssKb` | {'int': 2773} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 553} |
| `kind` | {'str': 553} |
| `source` | {'str': 553} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2773 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
