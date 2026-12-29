# sandbox_telemetry_parse — 2026-12-29 16:06:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1714413 lines=2448
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1106 |
| `process_role_sample` | 1106 |
| `store_fuse_start` | 228 |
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
| `chromeBrowserPssKb` | {'int': 1106} |
| `chromeGpuPssKb` | {'int': 1106} |
| `chromeOtherPssKb` | {'int': 1106} |
| `chromeProcesses` | {'int': 1106} |
| `chromeProfiles` | {'int': 1106} |
| `chromeRendererMaxPssKb` | {'int': 1106} |
| `chromeRendererPssKb` | {'int': 1106} |
| `chromeRenderers` | {'int': 1106} |
| `chromeTabs` | {'int': 1106} |
| `chromeTabsProbedProfiles` | {'int': 1106} |
| `chromeUtilityPssKb` | {'int': 1106} |
| `desktopPssKb` | {'int': 1106} |
| `hostPssKb` | {'int': 1106} |
| `initMode` | {'str': 1106} |
| `kind` | {'str': 1106} |
| `memAvailableKb` | {'int': 1106} |
| `memTotalKb` | {'int': 1106} |
| `memoryTuning` | {'bool': 1106} |
| `otherPssKb` | {'int': 1106} |
| `processes` | {'int': 1106} |
| `pssFallbackProcesses` | {'int': 1106} |
| `pssShmemKb` | {'int': 1106} |
| `shmemKb` | {'int': 1106} |
| `systemdProcesses` | {'int': 1106} |
| `systemdPssKb` | {'int': 1106} |
| `tmpfsDevShmKb` | {'int': 1106} |
| `tmpfsOtherKb` | {'int': 1106} |
| `tmpfsRunKb` | {'int': 1106} |
| `tmpfsRunUserKb` | {'int': 1106} |
| `tmpfsTailnetKb` | {'int': 1106} |
| `tmpfsTotalUsedKb` | {'int': 1106} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1106} |
| `boundedLogPssKb` | {'int': 1106} |
| `boxNodeOtherPssKb` | {'int': 1106} |
| `boxSystemPssKb` | {'int': 1106} |
| `cookiePersistPssKb` | {'int': 1106} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1106} |
| `desktopOtherPssKb` | {'int': 1106} |
| `egressTunnelPssKb` | {'int': 1106} |
| `execDaemonPrimaryPssKb` | {'int': 1106} |
| `execDaemonWindowProcesses` | {'int': 1106} |
| `execDaemonWindowPssKb` | {'int': 1106} |
| `exitWatchPssKb` | {'int': 1106} |
| `kind` | {'str': 1106} |
| `memoryTuning` | {'bool': 1106} |
| `memoryWatchPssKb` | {'int': 1106} |
| `picomPssKb` | {'int': 1106} |
| `playwrightServerPssKb` | {'int': 1106} |
| `playwrightWorkerPssKb` | {'int': 1106} |
| `sandHostPssKb` | {'int': 1106} |
| `sessionSyncPssKb` | {'int': 1106} |
| `storeFusePssKb` | {'int': 1106} |
| `supervisorPssKb` | {'int': 1106} |
| `systemdJournaldPssKb` | {'int': 1106} |
| `systemdOtherPssKb` | {'int': 1106} |
| `trustAnchorsPssKb` | {'int': 1106} |
| `uaGovernorPssKb` | {'int': 1106} |
| `unrecognizedNodeProcesses` | {'int': 1106} |
| `unrecognizedNodePssKb` | {'int': 1106} |
| `unrecognizedOtherPssKb` | {'int': 1106} |
| `webBotAuthPssKb` | {'int': 1106} |
| `websockifyPssKb` | {'int': 1106} |
| `windowRouterPssKb` | {'int': 1106} |
| `x11vncPssKb` | {'int': 1106} |
| `xfcePanelPssKb` | {'int': 1106} |
| `xfwm4PssKb` | {'int': 1106} |
| `xvfbPssKb` | {'int': 1106} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 228} |
| `kind` | {'str': 228} |
| `source` | {'str': 228} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1106 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
