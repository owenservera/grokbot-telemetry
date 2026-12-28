# sandbox_telemetry_parse — 2026-12-28 15:10:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=59498 lines=90
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 38 |
| `process_role_sample` | 38 |
| `store_fuse_start` | 6 |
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
| `chromeBrowserPssKb` | {'int': 38} |
| `chromeGpuPssKb` | {'int': 38} |
| `chromeOtherPssKb` | {'int': 38} |
| `chromeProcesses` | {'int': 38} |
| `chromeProfiles` | {'int': 38} |
| `chromeRendererMaxPssKb` | {'int': 38} |
| `chromeRendererPssKb` | {'int': 38} |
| `chromeRenderers` | {'int': 38} |
| `chromeTabs` | {'int': 38} |
| `chromeTabsProbedProfiles` | {'int': 38} |
| `chromeUtilityPssKb` | {'int': 38} |
| `desktopPssKb` | {'int': 38} |
| `hostPssKb` | {'int': 38} |
| `initMode` | {'str': 38} |
| `kind` | {'str': 38} |
| `memAvailableKb` | {'int': 38} |
| `memTotalKb` | {'int': 38} |
| `memoryTuning` | {'bool': 38} |
| `otherPssKb` | {'int': 38} |
| `processes` | {'int': 38} |
| `pssFallbackProcesses` | {'int': 38} |
| `pssShmemKb` | {'int': 38} |
| `shmemKb` | {'int': 38} |
| `systemdProcesses` | {'int': 38} |
| `systemdPssKb` | {'int': 38} |
| `tmpfsDevShmKb` | {'int': 38} |
| `tmpfsOtherKb` | {'int': 38} |
| `tmpfsRunKb` | {'int': 38} |
| `tmpfsRunUserKb` | {'int': 38} |
| `tmpfsTailnetKb` | {'int': 38} |
| `tmpfsTotalUsedKb` | {'int': 38} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 38} |
| `boundedLogPssKb` | {'int': 38} |
| `boxNodeOtherPssKb` | {'int': 38} |
| `boxSystemPssKb` | {'int': 38} |
| `cookiePersistPssKb` | {'int': 38} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 38} |
| `desktopOtherPssKb` | {'int': 38} |
| `egressTunnelPssKb` | {'int': 38} |
| `execDaemonPrimaryPssKb` | {'int': 38} |
| `execDaemonWindowProcesses` | {'int': 38} |
| `execDaemonWindowPssKb` | {'int': 38} |
| `exitWatchPssKb` | {'int': 38} |
| `kind` | {'str': 38} |
| `memoryTuning` | {'bool': 38} |
| `memoryWatchPssKb` | {'int': 38} |
| `picomPssKb` | {'int': 38} |
| `playwrightServerPssKb` | {'int': 38} |
| `playwrightWorkerPssKb` | {'int': 38} |
| `sandHostPssKb` | {'int': 38} |
| `sessionSyncPssKb` | {'int': 38} |
| `storeFusePssKb` | {'int': 38} |
| `supervisorPssKb` | {'int': 38} |
| `systemdJournaldPssKb` | {'int': 38} |
| `systemdOtherPssKb` | {'int': 38} |
| `trustAnchorsPssKb` | {'int': 38} |
| `uaGovernorPssKb` | {'int': 38} |
| `unrecognizedNodeProcesses` | {'int': 38} |
| `unrecognizedNodePssKb` | {'int': 38} |
| `unrecognizedOtherPssKb` | {'int': 38} |
| `webBotAuthPssKb` | {'int': 38} |
| `websockifyPssKb` | {'int': 38} |
| `windowRouterPssKb` | {'int': 38} |
| `x11vncPssKb` | {'int': 38} |
| `xfcePanelPssKb` | {'int': 38} |
| `xfwm4PssKb` | {'int': 38} |
| `xvfbPssKb` | {'int': 38} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 6} |
| `kind` | {'str': 6} |
| `source` | {'str': 6} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=38 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
