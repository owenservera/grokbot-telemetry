# sandbox_telemetry_parse — 2026-12-29 02:35:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=832802 lines=1190
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 537 |
| `process_role_sample` | 537 |
| `store_fuse_start` | 108 |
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
| `chromeBrowserPssKb` | {'int': 537} |
| `chromeGpuPssKb` | {'int': 537} |
| `chromeOtherPssKb` | {'int': 537} |
| `chromeProcesses` | {'int': 537} |
| `chromeProfiles` | {'int': 537} |
| `chromeRendererMaxPssKb` | {'int': 537} |
| `chromeRendererPssKb` | {'int': 537} |
| `chromeRenderers` | {'int': 537} |
| `chromeTabs` | {'int': 537} |
| `chromeTabsProbedProfiles` | {'int': 537} |
| `chromeUtilityPssKb` | {'int': 537} |
| `desktopPssKb` | {'int': 537} |
| `hostPssKb` | {'int': 537} |
| `initMode` | {'str': 537} |
| `kind` | {'str': 537} |
| `memAvailableKb` | {'int': 537} |
| `memTotalKb` | {'int': 537} |
| `memoryTuning` | {'bool': 537} |
| `otherPssKb` | {'int': 537} |
| `processes` | {'int': 537} |
| `pssFallbackProcesses` | {'int': 537} |
| `pssShmemKb` | {'int': 537} |
| `shmemKb` | {'int': 537} |
| `systemdProcesses` | {'int': 537} |
| `systemdPssKb` | {'int': 537} |
| `tmpfsDevShmKb` | {'int': 537} |
| `tmpfsOtherKb` | {'int': 537} |
| `tmpfsRunKb` | {'int': 537} |
| `tmpfsRunUserKb` | {'int': 537} |
| `tmpfsTailnetKb` | {'int': 537} |
| `tmpfsTotalUsedKb` | {'int': 537} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 537} |
| `boundedLogPssKb` | {'int': 537} |
| `boxNodeOtherPssKb` | {'int': 537} |
| `boxSystemPssKb` | {'int': 537} |
| `cookiePersistPssKb` | {'int': 537} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 537} |
| `desktopOtherPssKb` | {'int': 537} |
| `egressTunnelPssKb` | {'int': 537} |
| `execDaemonPrimaryPssKb` | {'int': 537} |
| `execDaemonWindowProcesses` | {'int': 537} |
| `execDaemonWindowPssKb` | {'int': 537} |
| `exitWatchPssKb` | {'int': 537} |
| `kind` | {'str': 537} |
| `memoryTuning` | {'bool': 537} |
| `memoryWatchPssKb` | {'int': 537} |
| `picomPssKb` | {'int': 537} |
| `playwrightServerPssKb` | {'int': 537} |
| `playwrightWorkerPssKb` | {'int': 537} |
| `sandHostPssKb` | {'int': 537} |
| `sessionSyncPssKb` | {'int': 537} |
| `storeFusePssKb` | {'int': 537} |
| `supervisorPssKb` | {'int': 537} |
| `systemdJournaldPssKb` | {'int': 537} |
| `systemdOtherPssKb` | {'int': 537} |
| `trustAnchorsPssKb` | {'int': 537} |
| `uaGovernorPssKb` | {'int': 537} |
| `unrecognizedNodeProcesses` | {'int': 537} |
| `unrecognizedNodePssKb` | {'int': 537} |
| `unrecognizedOtherPssKb` | {'int': 537} |
| `webBotAuthPssKb` | {'int': 537} |
| `websockifyPssKb` | {'int': 537} |
| `windowRouterPssKb` | {'int': 537} |
| `x11vncPssKb` | {'int': 537} |
| `xfcePanelPssKb` | {'int': 537} |
| `xfwm4PssKb` | {'int': 537} |
| `xvfbPssKb` | {'int': 537} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 108} |
| `kind` | {'str': 108} |
| `source` | {'str': 108} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=537 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
