# sandbox_telemetry_parse — 2026-12-30 11:26:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3017755 lines=4285
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1948 |
| `process_role_sample` | 1948 |
| `store_fuse_start` | 381 |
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
| `chromeBrowserPssKb` | {'int': 1948} |
| `chromeGpuPssKb` | {'int': 1948} |
| `chromeOtherPssKb` | {'int': 1948} |
| `chromeProcesses` | {'int': 1948} |
| `chromeProfiles` | {'int': 1948} |
| `chromeRendererMaxPssKb` | {'int': 1948} |
| `chromeRendererPssKb` | {'int': 1948} |
| `chromeRenderers` | {'int': 1948} |
| `chromeTabs` | {'int': 1948} |
| `chromeTabsProbedProfiles` | {'int': 1948} |
| `chromeUtilityPssKb` | {'int': 1948} |
| `desktopPssKb` | {'int': 1948} |
| `hostPssKb` | {'int': 1948} |
| `initMode` | {'str': 1948} |
| `kind` | {'str': 1948} |
| `memAvailableKb` | {'int': 1948} |
| `memTotalKb` | {'int': 1948} |
| `memoryTuning` | {'bool': 1948} |
| `otherPssKb` | {'int': 1948} |
| `processes` | {'int': 1948} |
| `pssFallbackProcesses` | {'int': 1948} |
| `pssShmemKb` | {'int': 1948} |
| `shmemKb` | {'int': 1948} |
| `systemdProcesses` | {'int': 1948} |
| `systemdPssKb` | {'int': 1948} |
| `tmpfsDevShmKb` | {'int': 1948} |
| `tmpfsOtherKb` | {'int': 1948} |
| `tmpfsRunKb` | {'int': 1948} |
| `tmpfsRunUserKb` | {'int': 1948} |
| `tmpfsTailnetKb` | {'int': 1948} |
| `tmpfsTotalUsedKb` | {'int': 1948} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1948} |
| `boundedLogPssKb` | {'int': 1948} |
| `boxNodeOtherPssKb` | {'int': 1948} |
| `boxSystemPssKb` | {'int': 1948} |
| `cookiePersistPssKb` | {'int': 1948} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1948} |
| `desktopOtherPssKb` | {'int': 1948} |
| `egressTunnelPssKb` | {'int': 1948} |
| `execDaemonPrimaryPssKb` | {'int': 1948} |
| `execDaemonWindowProcesses` | {'int': 1948} |
| `execDaemonWindowPssKb` | {'int': 1948} |
| `exitWatchPssKb` | {'int': 1948} |
| `kind` | {'str': 1948} |
| `memoryTuning` | {'bool': 1948} |
| `memoryWatchPssKb` | {'int': 1948} |
| `picomPssKb` | {'int': 1948} |
| `playwrightServerPssKb` | {'int': 1948} |
| `playwrightWorkerPssKb` | {'int': 1948} |
| `sandHostPssKb` | {'int': 1948} |
| `sessionSyncPssKb` | {'int': 1948} |
| `storeFusePssKb` | {'int': 1948} |
| `supervisorPssKb` | {'int': 1948} |
| `systemdJournaldPssKb` | {'int': 1948} |
| `systemdOtherPssKb` | {'int': 1948} |
| `trustAnchorsPssKb` | {'int': 1948} |
| `uaGovernorPssKb` | {'int': 1948} |
| `unrecognizedNodeProcesses` | {'int': 1948} |
| `unrecognizedNodePssKb` | {'int': 1948} |
| `unrecognizedOtherPssKb` | {'int': 1948} |
| `webBotAuthPssKb` | {'int': 1948} |
| `websockifyPssKb` | {'int': 1948} |
| `windowRouterPssKb` | {'int': 1948} |
| `x11vncPssKb` | {'int': 1948} |
| `xfcePanelPssKb` | {'int': 1948} |
| `xfwm4PssKb` | {'int': 1948} |
| `xvfbPssKb` | {'int': 1948} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 381} |
| `kind` | {'str': 381} |
| `source` | {'str': 381} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1948 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
