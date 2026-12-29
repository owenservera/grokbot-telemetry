# sandbox_telemetry_parse — 2026-12-29 19:59:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1995505 lines=2836
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1288 |
| `process_role_sample` | 1288 |
| `store_fuse_start` | 252 |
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
| `chromeBrowserPssKb` | {'int': 1288} |
| `chromeGpuPssKb` | {'int': 1288} |
| `chromeOtherPssKb` | {'int': 1288} |
| `chromeProcesses` | {'int': 1288} |
| `chromeProfiles` | {'int': 1288} |
| `chromeRendererMaxPssKb` | {'int': 1288} |
| `chromeRendererPssKb` | {'int': 1288} |
| `chromeRenderers` | {'int': 1288} |
| `chromeTabs` | {'int': 1288} |
| `chromeTabsProbedProfiles` | {'int': 1288} |
| `chromeUtilityPssKb` | {'int': 1288} |
| `desktopPssKb` | {'int': 1288} |
| `hostPssKb` | {'int': 1288} |
| `initMode` | {'str': 1288} |
| `kind` | {'str': 1288} |
| `memAvailableKb` | {'int': 1288} |
| `memTotalKb` | {'int': 1288} |
| `memoryTuning` | {'bool': 1288} |
| `otherPssKb` | {'int': 1288} |
| `processes` | {'int': 1288} |
| `pssFallbackProcesses` | {'int': 1288} |
| `pssShmemKb` | {'int': 1288} |
| `shmemKb` | {'int': 1288} |
| `systemdProcesses` | {'int': 1288} |
| `systemdPssKb` | {'int': 1288} |
| `tmpfsDevShmKb` | {'int': 1288} |
| `tmpfsOtherKb` | {'int': 1288} |
| `tmpfsRunKb` | {'int': 1288} |
| `tmpfsRunUserKb` | {'int': 1288} |
| `tmpfsTailnetKb` | {'int': 1288} |
| `tmpfsTotalUsedKb` | {'int': 1288} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1288} |
| `boundedLogPssKb` | {'int': 1288} |
| `boxNodeOtherPssKb` | {'int': 1288} |
| `boxSystemPssKb` | {'int': 1288} |
| `cookiePersistPssKb` | {'int': 1288} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1288} |
| `desktopOtherPssKb` | {'int': 1288} |
| `egressTunnelPssKb` | {'int': 1288} |
| `execDaemonPrimaryPssKb` | {'int': 1288} |
| `execDaemonWindowProcesses` | {'int': 1288} |
| `execDaemonWindowPssKb` | {'int': 1288} |
| `exitWatchPssKb` | {'int': 1288} |
| `kind` | {'str': 1288} |
| `memoryTuning` | {'bool': 1288} |
| `memoryWatchPssKb` | {'int': 1288} |
| `picomPssKb` | {'int': 1288} |
| `playwrightServerPssKb` | {'int': 1288} |
| `playwrightWorkerPssKb` | {'int': 1288} |
| `sandHostPssKb` | {'int': 1288} |
| `sessionSyncPssKb` | {'int': 1288} |
| `storeFusePssKb` | {'int': 1288} |
| `supervisorPssKb` | {'int': 1288} |
| `systemdJournaldPssKb` | {'int': 1288} |
| `systemdOtherPssKb` | {'int': 1288} |
| `trustAnchorsPssKb` | {'int': 1288} |
| `uaGovernorPssKb` | {'int': 1288} |
| `unrecognizedNodeProcesses` | {'int': 1288} |
| `unrecognizedNodePssKb` | {'int': 1288} |
| `unrecognizedOtherPssKb` | {'int': 1288} |
| `webBotAuthPssKb` | {'int': 1288} |
| `websockifyPssKb` | {'int': 1288} |
| `windowRouterPssKb` | {'int': 1288} |
| `x11vncPssKb` | {'int': 1288} |
| `xfcePanelPssKb` | {'int': 1288} |
| `xfwm4PssKb` | {'int': 1288} |
| `xvfbPssKb` | {'int': 1288} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 252} |
| `kind` | {'str': 252} |
| `source` | {'str': 252} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1288 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
