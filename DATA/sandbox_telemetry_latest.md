# sandbox_telemetry_parse — 2026-12-29 19:38:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1964730 lines=2795
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1268 |
| `process_role_sample` | 1268 |
| `store_fuse_start` | 251 |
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
| `chromeBrowserPssKb` | {'int': 1268} |
| `chromeGpuPssKb` | {'int': 1268} |
| `chromeOtherPssKb` | {'int': 1268} |
| `chromeProcesses` | {'int': 1268} |
| `chromeProfiles` | {'int': 1268} |
| `chromeRendererMaxPssKb` | {'int': 1268} |
| `chromeRendererPssKb` | {'int': 1268} |
| `chromeRenderers` | {'int': 1268} |
| `chromeTabs` | {'int': 1268} |
| `chromeTabsProbedProfiles` | {'int': 1268} |
| `chromeUtilityPssKb` | {'int': 1268} |
| `desktopPssKb` | {'int': 1268} |
| `hostPssKb` | {'int': 1268} |
| `initMode` | {'str': 1268} |
| `kind` | {'str': 1268} |
| `memAvailableKb` | {'int': 1268} |
| `memTotalKb` | {'int': 1268} |
| `memoryTuning` | {'bool': 1268} |
| `otherPssKb` | {'int': 1268} |
| `processes` | {'int': 1268} |
| `pssFallbackProcesses` | {'int': 1268} |
| `pssShmemKb` | {'int': 1268} |
| `shmemKb` | {'int': 1268} |
| `systemdProcesses` | {'int': 1268} |
| `systemdPssKb` | {'int': 1268} |
| `tmpfsDevShmKb` | {'int': 1268} |
| `tmpfsOtherKb` | {'int': 1268} |
| `tmpfsRunKb` | {'int': 1268} |
| `tmpfsRunUserKb` | {'int': 1268} |
| `tmpfsTailnetKb` | {'int': 1268} |
| `tmpfsTotalUsedKb` | {'int': 1268} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1268} |
| `boundedLogPssKb` | {'int': 1268} |
| `boxNodeOtherPssKb` | {'int': 1268} |
| `boxSystemPssKb` | {'int': 1268} |
| `cookiePersistPssKb` | {'int': 1268} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1268} |
| `desktopOtherPssKb` | {'int': 1268} |
| `egressTunnelPssKb` | {'int': 1268} |
| `execDaemonPrimaryPssKb` | {'int': 1268} |
| `execDaemonWindowProcesses` | {'int': 1268} |
| `execDaemonWindowPssKb` | {'int': 1268} |
| `exitWatchPssKb` | {'int': 1268} |
| `kind` | {'str': 1268} |
| `memoryTuning` | {'bool': 1268} |
| `memoryWatchPssKb` | {'int': 1268} |
| `picomPssKb` | {'int': 1268} |
| `playwrightServerPssKb` | {'int': 1268} |
| `playwrightWorkerPssKb` | {'int': 1268} |
| `sandHostPssKb` | {'int': 1268} |
| `sessionSyncPssKb` | {'int': 1268} |
| `storeFusePssKb` | {'int': 1268} |
| `supervisorPssKb` | {'int': 1268} |
| `systemdJournaldPssKb` | {'int': 1268} |
| `systemdOtherPssKb` | {'int': 1268} |
| `trustAnchorsPssKb` | {'int': 1268} |
| `uaGovernorPssKb` | {'int': 1268} |
| `unrecognizedNodeProcesses` | {'int': 1268} |
| `unrecognizedNodePssKb` | {'int': 1268} |
| `unrecognizedOtherPssKb` | {'int': 1268} |
| `webBotAuthPssKb` | {'int': 1268} |
| `websockifyPssKb` | {'int': 1268} |
| `windowRouterPssKb` | {'int': 1268} |
| `x11vncPssKb` | {'int': 1268} |
| `xfcePanelPssKb` | {'int': 1268} |
| `xfwm4PssKb` | {'int': 1268} |
| `xvfbPssKb` | {'int': 1268} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 251} |
| `kind` | {'str': 251} |
| `source` | {'str': 251} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1268 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
