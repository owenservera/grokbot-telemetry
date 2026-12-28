# sandbox_telemetry_parse — 2026-12-28 17:07:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=191065 lines=276
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 123 |
| `process_role_sample` | 123 |
| `store_fuse_start` | 22 |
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
| `chromeBrowserPssKb` | {'int': 123} |
| `chromeGpuPssKb` | {'int': 123} |
| `chromeOtherPssKb` | {'int': 123} |
| `chromeProcesses` | {'int': 123} |
| `chromeProfiles` | {'int': 123} |
| `chromeRendererMaxPssKb` | {'int': 123} |
| `chromeRendererPssKb` | {'int': 123} |
| `chromeRenderers` | {'int': 123} |
| `chromeTabs` | {'int': 123} |
| `chromeTabsProbedProfiles` | {'int': 123} |
| `chromeUtilityPssKb` | {'int': 123} |
| `desktopPssKb` | {'int': 123} |
| `hostPssKb` | {'int': 123} |
| `initMode` | {'str': 123} |
| `kind` | {'str': 123} |
| `memAvailableKb` | {'int': 123} |
| `memTotalKb` | {'int': 123} |
| `memoryTuning` | {'bool': 123} |
| `otherPssKb` | {'int': 123} |
| `processes` | {'int': 123} |
| `pssFallbackProcesses` | {'int': 123} |
| `pssShmemKb` | {'int': 123} |
| `shmemKb` | {'int': 123} |
| `systemdProcesses` | {'int': 123} |
| `systemdPssKb` | {'int': 123} |
| `tmpfsDevShmKb` | {'int': 123} |
| `tmpfsOtherKb` | {'int': 123} |
| `tmpfsRunKb` | {'int': 123} |
| `tmpfsRunUserKb` | {'int': 123} |
| `tmpfsTailnetKb` | {'int': 123} |
| `tmpfsTotalUsedKb` | {'int': 123} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 123} |
| `boundedLogPssKb` | {'int': 123} |
| `boxNodeOtherPssKb` | {'int': 123} |
| `boxSystemPssKb` | {'int': 123} |
| `cookiePersistPssKb` | {'int': 123} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 123} |
| `desktopOtherPssKb` | {'int': 123} |
| `egressTunnelPssKb` | {'int': 123} |
| `execDaemonPrimaryPssKb` | {'int': 123} |
| `execDaemonWindowProcesses` | {'int': 123} |
| `execDaemonWindowPssKb` | {'int': 123} |
| `exitWatchPssKb` | {'int': 123} |
| `kind` | {'str': 123} |
| `memoryTuning` | {'bool': 123} |
| `memoryWatchPssKb` | {'int': 123} |
| `picomPssKb` | {'int': 123} |
| `playwrightServerPssKb` | {'int': 123} |
| `playwrightWorkerPssKb` | {'int': 123} |
| `sandHostPssKb` | {'int': 123} |
| `sessionSyncPssKb` | {'int': 123} |
| `storeFusePssKb` | {'int': 123} |
| `supervisorPssKb` | {'int': 123} |
| `systemdJournaldPssKb` | {'int': 123} |
| `systemdOtherPssKb` | {'int': 123} |
| `trustAnchorsPssKb` | {'int': 123} |
| `uaGovernorPssKb` | {'int': 123} |
| `unrecognizedNodeProcesses` | {'int': 123} |
| `unrecognizedNodePssKb` | {'int': 123} |
| `unrecognizedOtherPssKb` | {'int': 123} |
| `webBotAuthPssKb` | {'int': 123} |
| `websockifyPssKb` | {'int': 123} |
| `windowRouterPssKb` | {'int': 123} |
| `x11vncPssKb` | {'int': 123} |
| `xfcePanelPssKb` | {'int': 123} |
| `xfwm4PssKb` | {'int': 123} |
| `xvfbPssKb` | {'int': 123} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 22} |
| `kind` | {'str': 22} |
| `source` | {'str': 22} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=123 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
