# sandbox_telemetry_parse — 2026-12-30 01:34:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2356501 lines=3349
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1521 |
| `process_role_sample` | 1521 |
| `store_fuse_start` | 299 |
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
| `chromeBrowserPssKb` | {'int': 1521} |
| `chromeGpuPssKb` | {'int': 1521} |
| `chromeOtherPssKb` | {'int': 1521} |
| `chromeProcesses` | {'int': 1521} |
| `chromeProfiles` | {'int': 1521} |
| `chromeRendererMaxPssKb` | {'int': 1521} |
| `chromeRendererPssKb` | {'int': 1521} |
| `chromeRenderers` | {'int': 1521} |
| `chromeTabs` | {'int': 1521} |
| `chromeTabsProbedProfiles` | {'int': 1521} |
| `chromeUtilityPssKb` | {'int': 1521} |
| `desktopPssKb` | {'int': 1521} |
| `hostPssKb` | {'int': 1521} |
| `initMode` | {'str': 1521} |
| `kind` | {'str': 1521} |
| `memAvailableKb` | {'int': 1521} |
| `memTotalKb` | {'int': 1521} |
| `memoryTuning` | {'bool': 1521} |
| `otherPssKb` | {'int': 1521} |
| `processes` | {'int': 1521} |
| `pssFallbackProcesses` | {'int': 1521} |
| `pssShmemKb` | {'int': 1521} |
| `shmemKb` | {'int': 1521} |
| `systemdProcesses` | {'int': 1521} |
| `systemdPssKb` | {'int': 1521} |
| `tmpfsDevShmKb` | {'int': 1521} |
| `tmpfsOtherKb` | {'int': 1521} |
| `tmpfsRunKb` | {'int': 1521} |
| `tmpfsRunUserKb` | {'int': 1521} |
| `tmpfsTailnetKb` | {'int': 1521} |
| `tmpfsTotalUsedKb` | {'int': 1521} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1521} |
| `boundedLogPssKb` | {'int': 1521} |
| `boxNodeOtherPssKb` | {'int': 1521} |
| `boxSystemPssKb` | {'int': 1521} |
| `cookiePersistPssKb` | {'int': 1521} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1521} |
| `desktopOtherPssKb` | {'int': 1521} |
| `egressTunnelPssKb` | {'int': 1521} |
| `execDaemonPrimaryPssKb` | {'int': 1521} |
| `execDaemonWindowProcesses` | {'int': 1521} |
| `execDaemonWindowPssKb` | {'int': 1521} |
| `exitWatchPssKb` | {'int': 1521} |
| `kind` | {'str': 1521} |
| `memoryTuning` | {'bool': 1521} |
| `memoryWatchPssKb` | {'int': 1521} |
| `picomPssKb` | {'int': 1521} |
| `playwrightServerPssKb` | {'int': 1521} |
| `playwrightWorkerPssKb` | {'int': 1521} |
| `sandHostPssKb` | {'int': 1521} |
| `sessionSyncPssKb` | {'int': 1521} |
| `storeFusePssKb` | {'int': 1521} |
| `supervisorPssKb` | {'int': 1521} |
| `systemdJournaldPssKb` | {'int': 1521} |
| `systemdOtherPssKb` | {'int': 1521} |
| `trustAnchorsPssKb` | {'int': 1521} |
| `uaGovernorPssKb` | {'int': 1521} |
| `unrecognizedNodeProcesses` | {'int': 1521} |
| `unrecognizedNodePssKb` | {'int': 1521} |
| `unrecognizedOtherPssKb` | {'int': 1521} |
| `webBotAuthPssKb` | {'int': 1521} |
| `websockifyPssKb` | {'int': 1521} |
| `windowRouterPssKb` | {'int': 1521} |
| `x11vncPssKb` | {'int': 1521} |
| `xfcePanelPssKb` | {'int': 1521} |
| `xfwm4PssKb` | {'int': 1521} |
| `xvfbPssKb` | {'int': 1521} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 299} |
| `kind` | {'str': 299} |
| `source` | {'str': 299} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1521 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
