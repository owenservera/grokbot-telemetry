# sandbox_telemetry_parse — 2026-12-29 02:33:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=829731 lines=1186
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 535 |
| `process_role_sample` | 535 |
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
| `chromeBrowserPssKb` | {'int': 535} |
| `chromeGpuPssKb` | {'int': 535} |
| `chromeOtherPssKb` | {'int': 535} |
| `chromeProcesses` | {'int': 535} |
| `chromeProfiles` | {'int': 535} |
| `chromeRendererMaxPssKb` | {'int': 535} |
| `chromeRendererPssKb` | {'int': 535} |
| `chromeRenderers` | {'int': 535} |
| `chromeTabs` | {'int': 535} |
| `chromeTabsProbedProfiles` | {'int': 535} |
| `chromeUtilityPssKb` | {'int': 535} |
| `desktopPssKb` | {'int': 535} |
| `hostPssKb` | {'int': 535} |
| `initMode` | {'str': 535} |
| `kind` | {'str': 535} |
| `memAvailableKb` | {'int': 535} |
| `memTotalKb` | {'int': 535} |
| `memoryTuning` | {'bool': 535} |
| `otherPssKb` | {'int': 535} |
| `processes` | {'int': 535} |
| `pssFallbackProcesses` | {'int': 535} |
| `pssShmemKb` | {'int': 535} |
| `shmemKb` | {'int': 535} |
| `systemdProcesses` | {'int': 535} |
| `systemdPssKb` | {'int': 535} |
| `tmpfsDevShmKb` | {'int': 535} |
| `tmpfsOtherKb` | {'int': 535} |
| `tmpfsRunKb` | {'int': 535} |
| `tmpfsRunUserKb` | {'int': 535} |
| `tmpfsTailnetKb` | {'int': 535} |
| `tmpfsTotalUsedKb` | {'int': 535} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 535} |
| `boundedLogPssKb` | {'int': 535} |
| `boxNodeOtherPssKb` | {'int': 535} |
| `boxSystemPssKb` | {'int': 535} |
| `cookiePersistPssKb` | {'int': 535} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 535} |
| `desktopOtherPssKb` | {'int': 535} |
| `egressTunnelPssKb` | {'int': 535} |
| `execDaemonPrimaryPssKb` | {'int': 535} |
| `execDaemonWindowProcesses` | {'int': 535} |
| `execDaemonWindowPssKb` | {'int': 535} |
| `exitWatchPssKb` | {'int': 535} |
| `kind` | {'str': 535} |
| `memoryTuning` | {'bool': 535} |
| `memoryWatchPssKb` | {'int': 535} |
| `picomPssKb` | {'int': 535} |
| `playwrightServerPssKb` | {'int': 535} |
| `playwrightWorkerPssKb` | {'int': 535} |
| `sandHostPssKb` | {'int': 535} |
| `sessionSyncPssKb` | {'int': 535} |
| `storeFusePssKb` | {'int': 535} |
| `supervisorPssKb` | {'int': 535} |
| `systemdJournaldPssKb` | {'int': 535} |
| `systemdOtherPssKb` | {'int': 535} |
| `trustAnchorsPssKb` | {'int': 535} |
| `uaGovernorPssKb` | {'int': 535} |
| `unrecognizedNodeProcesses` | {'int': 535} |
| `unrecognizedNodePssKb` | {'int': 535} |
| `unrecognizedOtherPssKb` | {'int': 535} |
| `webBotAuthPssKb` | {'int': 535} |
| `websockifyPssKb` | {'int': 535} |
| `windowRouterPssKb` | {'int': 535} |
| `x11vncPssKb` | {'int': 535} |
| `xfcePanelPssKb` | {'int': 535} |
| `xfwm4PssKb` | {'int': 535} |
| `xvfbPssKb` | {'int': 535} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 108} |
| `kind` | {'str': 108} |
| `source` | {'str': 108} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=535 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
