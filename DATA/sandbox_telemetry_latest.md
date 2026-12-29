# sandbox_telemetry_parse — 2026-12-29 19:49:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1980077 lines=2815
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1278 |
| `process_role_sample` | 1278 |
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
| `chromeBrowserPssKb` | {'int': 1278} |
| `chromeGpuPssKb` | {'int': 1278} |
| `chromeOtherPssKb` | {'int': 1278} |
| `chromeProcesses` | {'int': 1278} |
| `chromeProfiles` | {'int': 1278} |
| `chromeRendererMaxPssKb` | {'int': 1278} |
| `chromeRendererPssKb` | {'int': 1278} |
| `chromeRenderers` | {'int': 1278} |
| `chromeTabs` | {'int': 1278} |
| `chromeTabsProbedProfiles` | {'int': 1278} |
| `chromeUtilityPssKb` | {'int': 1278} |
| `desktopPssKb` | {'int': 1278} |
| `hostPssKb` | {'int': 1278} |
| `initMode` | {'str': 1278} |
| `kind` | {'str': 1278} |
| `memAvailableKb` | {'int': 1278} |
| `memTotalKb` | {'int': 1278} |
| `memoryTuning` | {'bool': 1278} |
| `otherPssKb` | {'int': 1278} |
| `processes` | {'int': 1278} |
| `pssFallbackProcesses` | {'int': 1278} |
| `pssShmemKb` | {'int': 1278} |
| `shmemKb` | {'int': 1278} |
| `systemdProcesses` | {'int': 1278} |
| `systemdPssKb` | {'int': 1278} |
| `tmpfsDevShmKb` | {'int': 1278} |
| `tmpfsOtherKb` | {'int': 1278} |
| `tmpfsRunKb` | {'int': 1278} |
| `tmpfsRunUserKb` | {'int': 1278} |
| `tmpfsTailnetKb` | {'int': 1278} |
| `tmpfsTotalUsedKb` | {'int': 1278} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1278} |
| `boundedLogPssKb` | {'int': 1278} |
| `boxNodeOtherPssKb` | {'int': 1278} |
| `boxSystemPssKb` | {'int': 1278} |
| `cookiePersistPssKb` | {'int': 1278} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1278} |
| `desktopOtherPssKb` | {'int': 1278} |
| `egressTunnelPssKb` | {'int': 1278} |
| `execDaemonPrimaryPssKb` | {'int': 1278} |
| `execDaemonWindowProcesses` | {'int': 1278} |
| `execDaemonWindowPssKb` | {'int': 1278} |
| `exitWatchPssKb` | {'int': 1278} |
| `kind` | {'str': 1278} |
| `memoryTuning` | {'bool': 1278} |
| `memoryWatchPssKb` | {'int': 1278} |
| `picomPssKb` | {'int': 1278} |
| `playwrightServerPssKb` | {'int': 1278} |
| `playwrightWorkerPssKb` | {'int': 1278} |
| `sandHostPssKb` | {'int': 1278} |
| `sessionSyncPssKb` | {'int': 1278} |
| `storeFusePssKb` | {'int': 1278} |
| `supervisorPssKb` | {'int': 1278} |
| `systemdJournaldPssKb` | {'int': 1278} |
| `systemdOtherPssKb` | {'int': 1278} |
| `trustAnchorsPssKb` | {'int': 1278} |
| `uaGovernorPssKb` | {'int': 1278} |
| `unrecognizedNodeProcesses` | {'int': 1278} |
| `unrecognizedNodePssKb` | {'int': 1278} |
| `unrecognizedOtherPssKb` | {'int': 1278} |
| `webBotAuthPssKb` | {'int': 1278} |
| `websockifyPssKb` | {'int': 1278} |
| `windowRouterPssKb` | {'int': 1278} |
| `x11vncPssKb` | {'int': 1278} |
| `xfcePanelPssKb` | {'int': 1278} |
| `xfwm4PssKb` | {'int': 1278} |
| `xvfbPssKb` | {'int': 1278} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 251} |
| `kind` | {'str': 251} |
| `source` | {'str': 251} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1278 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
