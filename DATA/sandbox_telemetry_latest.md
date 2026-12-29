# sandbox_telemetry_parse — 2026-12-29 02:25:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=826591 lines=1181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 533 |
| `process_role_sample` | 533 |
| `store_fuse_start` | 107 |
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
| `chromeBrowserPssKb` | {'int': 533} |
| `chromeGpuPssKb` | {'int': 533} |
| `chromeOtherPssKb` | {'int': 533} |
| `chromeProcesses` | {'int': 533} |
| `chromeProfiles` | {'int': 533} |
| `chromeRendererMaxPssKb` | {'int': 533} |
| `chromeRendererPssKb` | {'int': 533} |
| `chromeRenderers` | {'int': 533} |
| `chromeTabs` | {'int': 533} |
| `chromeTabsProbedProfiles` | {'int': 533} |
| `chromeUtilityPssKb` | {'int': 533} |
| `desktopPssKb` | {'int': 533} |
| `hostPssKb` | {'int': 533} |
| `initMode` | {'str': 533} |
| `kind` | {'str': 533} |
| `memAvailableKb` | {'int': 533} |
| `memTotalKb` | {'int': 533} |
| `memoryTuning` | {'bool': 533} |
| `otherPssKb` | {'int': 533} |
| `processes` | {'int': 533} |
| `pssFallbackProcesses` | {'int': 533} |
| `pssShmemKb` | {'int': 533} |
| `shmemKb` | {'int': 533} |
| `systemdProcesses` | {'int': 533} |
| `systemdPssKb` | {'int': 533} |
| `tmpfsDevShmKb` | {'int': 533} |
| `tmpfsOtherKb` | {'int': 533} |
| `tmpfsRunKb` | {'int': 533} |
| `tmpfsRunUserKb` | {'int': 533} |
| `tmpfsTailnetKb` | {'int': 533} |
| `tmpfsTotalUsedKb` | {'int': 533} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 533} |
| `boundedLogPssKb` | {'int': 533} |
| `boxNodeOtherPssKb` | {'int': 533} |
| `boxSystemPssKb` | {'int': 533} |
| `cookiePersistPssKb` | {'int': 533} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 533} |
| `desktopOtherPssKb` | {'int': 533} |
| `egressTunnelPssKb` | {'int': 533} |
| `execDaemonPrimaryPssKb` | {'int': 533} |
| `execDaemonWindowProcesses` | {'int': 533} |
| `execDaemonWindowPssKb` | {'int': 533} |
| `exitWatchPssKb` | {'int': 533} |
| `kind` | {'str': 533} |
| `memoryTuning` | {'bool': 533} |
| `memoryWatchPssKb` | {'int': 533} |
| `picomPssKb` | {'int': 533} |
| `playwrightServerPssKb` | {'int': 533} |
| `playwrightWorkerPssKb` | {'int': 533} |
| `sandHostPssKb` | {'int': 533} |
| `sessionSyncPssKb` | {'int': 533} |
| `storeFusePssKb` | {'int': 533} |
| `supervisorPssKb` | {'int': 533} |
| `systemdJournaldPssKb` | {'int': 533} |
| `systemdOtherPssKb` | {'int': 533} |
| `trustAnchorsPssKb` | {'int': 533} |
| `uaGovernorPssKb` | {'int': 533} |
| `unrecognizedNodeProcesses` | {'int': 533} |
| `unrecognizedNodePssKb` | {'int': 533} |
| `unrecognizedOtherPssKb` | {'int': 533} |
| `webBotAuthPssKb` | {'int': 533} |
| `websockifyPssKb` | {'int': 533} |
| `windowRouterPssKb` | {'int': 533} |
| `x11vncPssKb` | {'int': 533} |
| `xfcePanelPssKb` | {'int': 533} |
| `xfwm4PssKb` | {'int': 533} |
| `xvfbPssKb` | {'int': 533} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 107} |
| `kind` | {'str': 107} |
| `source` | {'str': 107} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=533 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
