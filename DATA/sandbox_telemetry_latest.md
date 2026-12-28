# sandbox_telemetry_parse — 2026-12-29 00:08:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=670227 lines=963
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 432 |
| `process_role_sample` | 432 |
| `store_fuse_start` | 91 |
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
| `chromeBrowserPssKb` | {'int': 432} |
| `chromeGpuPssKb` | {'int': 432} |
| `chromeOtherPssKb` | {'int': 432} |
| `chromeProcesses` | {'int': 432} |
| `chromeProfiles` | {'int': 432} |
| `chromeRendererMaxPssKb` | {'int': 432} |
| `chromeRendererPssKb` | {'int': 432} |
| `chromeRenderers` | {'int': 432} |
| `chromeTabs` | {'int': 432} |
| `chromeTabsProbedProfiles` | {'int': 432} |
| `chromeUtilityPssKb` | {'int': 432} |
| `desktopPssKb` | {'int': 432} |
| `hostPssKb` | {'int': 432} |
| `initMode` | {'str': 432} |
| `kind` | {'str': 432} |
| `memAvailableKb` | {'int': 432} |
| `memTotalKb` | {'int': 432} |
| `memoryTuning` | {'bool': 432} |
| `otherPssKb` | {'int': 432} |
| `processes` | {'int': 432} |
| `pssFallbackProcesses` | {'int': 432} |
| `pssShmemKb` | {'int': 432} |
| `shmemKb` | {'int': 432} |
| `systemdProcesses` | {'int': 432} |
| `systemdPssKb` | {'int': 432} |
| `tmpfsDevShmKb` | {'int': 432} |
| `tmpfsOtherKb` | {'int': 432} |
| `tmpfsRunKb` | {'int': 432} |
| `tmpfsRunUserKb` | {'int': 432} |
| `tmpfsTailnetKb` | {'int': 432} |
| `tmpfsTotalUsedKb` | {'int': 432} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 432} |
| `boundedLogPssKb` | {'int': 432} |
| `boxNodeOtherPssKb` | {'int': 432} |
| `boxSystemPssKb` | {'int': 432} |
| `cookiePersistPssKb` | {'int': 432} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 432} |
| `desktopOtherPssKb` | {'int': 432} |
| `egressTunnelPssKb` | {'int': 432} |
| `execDaemonPrimaryPssKb` | {'int': 432} |
| `execDaemonWindowProcesses` | {'int': 432} |
| `execDaemonWindowPssKb` | {'int': 432} |
| `exitWatchPssKb` | {'int': 432} |
| `kind` | {'str': 432} |
| `memoryTuning` | {'bool': 432} |
| `memoryWatchPssKb` | {'int': 432} |
| `picomPssKb` | {'int': 432} |
| `playwrightServerPssKb` | {'int': 432} |
| `playwrightWorkerPssKb` | {'int': 432} |
| `sandHostPssKb` | {'int': 432} |
| `sessionSyncPssKb` | {'int': 432} |
| `storeFusePssKb` | {'int': 432} |
| `supervisorPssKb` | {'int': 432} |
| `systemdJournaldPssKb` | {'int': 432} |
| `systemdOtherPssKb` | {'int': 432} |
| `trustAnchorsPssKb` | {'int': 432} |
| `uaGovernorPssKb` | {'int': 432} |
| `unrecognizedNodeProcesses` | {'int': 432} |
| `unrecognizedNodePssKb` | {'int': 432} |
| `unrecognizedOtherPssKb` | {'int': 432} |
| `webBotAuthPssKb` | {'int': 432} |
| `websockifyPssKb` | {'int': 432} |
| `windowRouterPssKb` | {'int': 432} |
| `x11vncPssKb` | {'int': 432} |
| `xfcePanelPssKb` | {'int': 432} |
| `xfwm4PssKb` | {'int': 432} |
| `xvfbPssKb` | {'int': 432} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 91} |
| `kind` | {'str': 91} |
| `source` | {'str': 91} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=432 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
