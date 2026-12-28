# sandbox_telemetry_parse — 2026-12-28 17:58:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=248426 lines=359
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 160 |
| `process_role_sample` | 160 |
| `store_fuse_start` | 31 |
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
| `chromeBrowserPssKb` | {'int': 160} |
| `chromeGpuPssKb` | {'int': 160} |
| `chromeOtherPssKb` | {'int': 160} |
| `chromeProcesses` | {'int': 160} |
| `chromeProfiles` | {'int': 160} |
| `chromeRendererMaxPssKb` | {'int': 160} |
| `chromeRendererPssKb` | {'int': 160} |
| `chromeRenderers` | {'int': 160} |
| `chromeTabs` | {'int': 160} |
| `chromeTabsProbedProfiles` | {'int': 160} |
| `chromeUtilityPssKb` | {'int': 160} |
| `desktopPssKb` | {'int': 160} |
| `hostPssKb` | {'int': 160} |
| `initMode` | {'str': 160} |
| `kind` | {'str': 160} |
| `memAvailableKb` | {'int': 160} |
| `memTotalKb` | {'int': 160} |
| `memoryTuning` | {'bool': 160} |
| `otherPssKb` | {'int': 160} |
| `processes` | {'int': 160} |
| `pssFallbackProcesses` | {'int': 160} |
| `pssShmemKb` | {'int': 160} |
| `shmemKb` | {'int': 160} |
| `systemdProcesses` | {'int': 160} |
| `systemdPssKb` | {'int': 160} |
| `tmpfsDevShmKb` | {'int': 160} |
| `tmpfsOtherKb` | {'int': 160} |
| `tmpfsRunKb` | {'int': 160} |
| `tmpfsRunUserKb` | {'int': 160} |
| `tmpfsTailnetKb` | {'int': 160} |
| `tmpfsTotalUsedKb` | {'int': 160} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 160} |
| `boundedLogPssKb` | {'int': 160} |
| `boxNodeOtherPssKb` | {'int': 160} |
| `boxSystemPssKb` | {'int': 160} |
| `cookiePersistPssKb` | {'int': 160} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 160} |
| `desktopOtherPssKb` | {'int': 160} |
| `egressTunnelPssKb` | {'int': 160} |
| `execDaemonPrimaryPssKb` | {'int': 160} |
| `execDaemonWindowProcesses` | {'int': 160} |
| `execDaemonWindowPssKb` | {'int': 160} |
| `exitWatchPssKb` | {'int': 160} |
| `kind` | {'str': 160} |
| `memoryTuning` | {'bool': 160} |
| `memoryWatchPssKb` | {'int': 160} |
| `picomPssKb` | {'int': 160} |
| `playwrightServerPssKb` | {'int': 160} |
| `playwrightWorkerPssKb` | {'int': 160} |
| `sandHostPssKb` | {'int': 160} |
| `sessionSyncPssKb` | {'int': 160} |
| `storeFusePssKb` | {'int': 160} |
| `supervisorPssKb` | {'int': 160} |
| `systemdJournaldPssKb` | {'int': 160} |
| `systemdOtherPssKb` | {'int': 160} |
| `trustAnchorsPssKb` | {'int': 160} |
| `uaGovernorPssKb` | {'int': 160} |
| `unrecognizedNodeProcesses` | {'int': 160} |
| `unrecognizedNodePssKb` | {'int': 160} |
| `unrecognizedOtherPssKb` | {'int': 160} |
| `webBotAuthPssKb` | {'int': 160} |
| `websockifyPssKb` | {'int': 160} |
| `windowRouterPssKb` | {'int': 160} |
| `x11vncPssKb` | {'int': 160} |
| `xfcePanelPssKb` | {'int': 160} |
| `xfwm4PssKb` | {'int': 160} |
| `xvfbPssKb` | {'int': 160} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 31} |
| `kind` | {'str': 31} |
| `source` | {'str': 31} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=160 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
