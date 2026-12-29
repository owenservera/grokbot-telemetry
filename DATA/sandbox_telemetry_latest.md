# sandbox_telemetry_parse — 2026-12-29 03:59:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=923047 lines=1323
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 595 |
| `process_role_sample` | 595 |
| `store_fuse_start` | 125 |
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
| `chromeBrowserPssKb` | {'int': 595} |
| `chromeGpuPssKb` | {'int': 595} |
| `chromeOtherPssKb` | {'int': 595} |
| `chromeProcesses` | {'int': 595} |
| `chromeProfiles` | {'int': 595} |
| `chromeRendererMaxPssKb` | {'int': 595} |
| `chromeRendererPssKb` | {'int': 595} |
| `chromeRenderers` | {'int': 595} |
| `chromeTabs` | {'int': 595} |
| `chromeTabsProbedProfiles` | {'int': 595} |
| `chromeUtilityPssKb` | {'int': 595} |
| `desktopPssKb` | {'int': 595} |
| `hostPssKb` | {'int': 595} |
| `initMode` | {'str': 595} |
| `kind` | {'str': 595} |
| `memAvailableKb` | {'int': 595} |
| `memTotalKb` | {'int': 595} |
| `memoryTuning` | {'bool': 595} |
| `otherPssKb` | {'int': 595} |
| `processes` | {'int': 595} |
| `pssFallbackProcesses` | {'int': 595} |
| `pssShmemKb` | {'int': 595} |
| `shmemKb` | {'int': 595} |
| `systemdProcesses` | {'int': 595} |
| `systemdPssKb` | {'int': 595} |
| `tmpfsDevShmKb` | {'int': 595} |
| `tmpfsOtherKb` | {'int': 595} |
| `tmpfsRunKb` | {'int': 595} |
| `tmpfsRunUserKb` | {'int': 595} |
| `tmpfsTailnetKb` | {'int': 595} |
| `tmpfsTotalUsedKb` | {'int': 595} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 595} |
| `boundedLogPssKb` | {'int': 595} |
| `boxNodeOtherPssKb` | {'int': 595} |
| `boxSystemPssKb` | {'int': 595} |
| `cookiePersistPssKb` | {'int': 595} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 595} |
| `desktopOtherPssKb` | {'int': 595} |
| `egressTunnelPssKb` | {'int': 595} |
| `execDaemonPrimaryPssKb` | {'int': 595} |
| `execDaemonWindowProcesses` | {'int': 595} |
| `execDaemonWindowPssKb` | {'int': 595} |
| `exitWatchPssKb` | {'int': 595} |
| `kind` | {'str': 595} |
| `memoryTuning` | {'bool': 595} |
| `memoryWatchPssKb` | {'int': 595} |
| `picomPssKb` | {'int': 595} |
| `playwrightServerPssKb` | {'int': 595} |
| `playwrightWorkerPssKb` | {'int': 595} |
| `sandHostPssKb` | {'int': 595} |
| `sessionSyncPssKb` | {'int': 595} |
| `storeFusePssKb` | {'int': 595} |
| `supervisorPssKb` | {'int': 595} |
| `systemdJournaldPssKb` | {'int': 595} |
| `systemdOtherPssKb` | {'int': 595} |
| `trustAnchorsPssKb` | {'int': 595} |
| `uaGovernorPssKb` | {'int': 595} |
| `unrecognizedNodeProcesses` | {'int': 595} |
| `unrecognizedNodePssKb` | {'int': 595} |
| `unrecognizedOtherPssKb` | {'int': 595} |
| `webBotAuthPssKb` | {'int': 595} |
| `websockifyPssKb` | {'int': 595} |
| `windowRouterPssKb` | {'int': 595} |
| `x11vncPssKb` | {'int': 595} |
| `xfcePanelPssKb` | {'int': 595} |
| `xfwm4PssKb` | {'int': 595} |
| `xvfbPssKb` | {'int': 595} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 125} |
| `kind` | {'str': 125} |
| `source` | {'str': 125} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=595 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
