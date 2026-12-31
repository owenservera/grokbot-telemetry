# sandbox_telemetry_parse — 2026-12-31 18:12:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5016995 lines=7151
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3237 |
| `process_role_sample` | 3237 |
| `store_fuse_start` | 665 |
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
| `chromeBrowserPssKb` | {'int': 3237} |
| `chromeGpuPssKb` | {'int': 3237} |
| `chromeOtherPssKb` | {'int': 3237} |
| `chromeProcesses` | {'int': 3237} |
| `chromeProfiles` | {'int': 3237} |
| `chromeRendererMaxPssKb` | {'int': 3237} |
| `chromeRendererPssKb` | {'int': 3237} |
| `chromeRenderers` | {'int': 3237} |
| `chromeTabs` | {'int': 3237} |
| `chromeTabsProbedProfiles` | {'int': 3237} |
| `chromeUtilityPssKb` | {'int': 3237} |
| `desktopPssKb` | {'int': 3237} |
| `hostPssKb` | {'int': 3237} |
| `initMode` | {'str': 3237} |
| `kind` | {'str': 3237} |
| `memAvailableKb` | {'int': 3237} |
| `memTotalKb` | {'int': 3237} |
| `memoryTuning` | {'bool': 3237} |
| `otherPssKb` | {'int': 3237} |
| `processes` | {'int': 3237} |
| `pssFallbackProcesses` | {'int': 3237} |
| `pssShmemKb` | {'int': 3237} |
| `shmemKb` | {'int': 3237} |
| `systemdProcesses` | {'int': 3237} |
| `systemdPssKb` | {'int': 3237} |
| `tmpfsDevShmKb` | {'int': 3237} |
| `tmpfsOtherKb` | {'int': 3237} |
| `tmpfsRunKb` | {'int': 3237} |
| `tmpfsRunUserKb` | {'int': 3237} |
| `tmpfsTailnetKb` | {'int': 3237} |
| `tmpfsTotalUsedKb` | {'int': 3237} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3237} |
| `boundedLogPssKb` | {'int': 3237} |
| `boxNodeOtherPssKb` | {'int': 3237} |
| `boxSystemPssKb` | {'int': 3237} |
| `cookiePersistPssKb` | {'int': 3237} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3237} |
| `desktopOtherPssKb` | {'int': 3237} |
| `egressTunnelPssKb` | {'int': 3237} |
| `execDaemonPrimaryPssKb` | {'int': 3237} |
| `execDaemonWindowProcesses` | {'int': 3237} |
| `execDaemonWindowPssKb` | {'int': 3237} |
| `exitWatchPssKb` | {'int': 3237} |
| `kind` | {'str': 3237} |
| `memoryTuning` | {'bool': 3237} |
| `memoryWatchPssKb` | {'int': 3237} |
| `picomPssKb` | {'int': 3237} |
| `playwrightServerPssKb` | {'int': 3237} |
| `playwrightWorkerPssKb` | {'int': 3237} |
| `sandHostPssKb` | {'int': 3237} |
| `sessionSyncPssKb` | {'int': 3237} |
| `storeFusePssKb` | {'int': 3237} |
| `supervisorPssKb` | {'int': 3237} |
| `systemdJournaldPssKb` | {'int': 3237} |
| `systemdOtherPssKb` | {'int': 3237} |
| `trustAnchorsPssKb` | {'int': 3237} |
| `uaGovernorPssKb` | {'int': 3237} |
| `unrecognizedNodeProcesses` | {'int': 3237} |
| `unrecognizedNodePssKb` | {'int': 3237} |
| `unrecognizedOtherPssKb` | {'int': 3237} |
| `webBotAuthPssKb` | {'int': 3237} |
| `websockifyPssKb` | {'int': 3237} |
| `windowRouterPssKb` | {'int': 3237} |
| `x11vncPssKb` | {'int': 3237} |
| `xfcePanelPssKb` | {'int': 3237} |
| `xfwm4PssKb` | {'int': 3237} |
| `xvfbPssKb` | {'int': 3237} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 665} |
| `kind` | {'str': 665} |
| `source` | {'str': 665} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3237 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
