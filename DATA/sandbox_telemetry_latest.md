# sandbox_telemetry_parse — 2026-12-29 19:44:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1973938 lines=2807
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1274 |
| `process_role_sample` | 1274 |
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
| `chromeBrowserPssKb` | {'int': 1274} |
| `chromeGpuPssKb` | {'int': 1274} |
| `chromeOtherPssKb` | {'int': 1274} |
| `chromeProcesses` | {'int': 1274} |
| `chromeProfiles` | {'int': 1274} |
| `chromeRendererMaxPssKb` | {'int': 1274} |
| `chromeRendererPssKb` | {'int': 1274} |
| `chromeRenderers` | {'int': 1274} |
| `chromeTabs` | {'int': 1274} |
| `chromeTabsProbedProfiles` | {'int': 1274} |
| `chromeUtilityPssKb` | {'int': 1274} |
| `desktopPssKb` | {'int': 1274} |
| `hostPssKb` | {'int': 1274} |
| `initMode` | {'str': 1274} |
| `kind` | {'str': 1274} |
| `memAvailableKb` | {'int': 1274} |
| `memTotalKb` | {'int': 1274} |
| `memoryTuning` | {'bool': 1274} |
| `otherPssKb` | {'int': 1274} |
| `processes` | {'int': 1274} |
| `pssFallbackProcesses` | {'int': 1274} |
| `pssShmemKb` | {'int': 1274} |
| `shmemKb` | {'int': 1274} |
| `systemdProcesses` | {'int': 1274} |
| `systemdPssKb` | {'int': 1274} |
| `tmpfsDevShmKb` | {'int': 1274} |
| `tmpfsOtherKb` | {'int': 1274} |
| `tmpfsRunKb` | {'int': 1274} |
| `tmpfsRunUserKb` | {'int': 1274} |
| `tmpfsTailnetKb` | {'int': 1274} |
| `tmpfsTotalUsedKb` | {'int': 1274} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1274} |
| `boundedLogPssKb` | {'int': 1274} |
| `boxNodeOtherPssKb` | {'int': 1274} |
| `boxSystemPssKb` | {'int': 1274} |
| `cookiePersistPssKb` | {'int': 1274} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1274} |
| `desktopOtherPssKb` | {'int': 1274} |
| `egressTunnelPssKb` | {'int': 1274} |
| `execDaemonPrimaryPssKb` | {'int': 1274} |
| `execDaemonWindowProcesses` | {'int': 1274} |
| `execDaemonWindowPssKb` | {'int': 1274} |
| `exitWatchPssKb` | {'int': 1274} |
| `kind` | {'str': 1274} |
| `memoryTuning` | {'bool': 1274} |
| `memoryWatchPssKb` | {'int': 1274} |
| `picomPssKb` | {'int': 1274} |
| `playwrightServerPssKb` | {'int': 1274} |
| `playwrightWorkerPssKb` | {'int': 1274} |
| `sandHostPssKb` | {'int': 1274} |
| `sessionSyncPssKb` | {'int': 1274} |
| `storeFusePssKb` | {'int': 1274} |
| `supervisorPssKb` | {'int': 1274} |
| `systemdJournaldPssKb` | {'int': 1274} |
| `systemdOtherPssKb` | {'int': 1274} |
| `trustAnchorsPssKb` | {'int': 1274} |
| `uaGovernorPssKb` | {'int': 1274} |
| `unrecognizedNodeProcesses` | {'int': 1274} |
| `unrecognizedNodePssKb` | {'int': 1274} |
| `unrecognizedOtherPssKb` | {'int': 1274} |
| `webBotAuthPssKb` | {'int': 1274} |
| `websockifyPssKb` | {'int': 1274} |
| `windowRouterPssKb` | {'int': 1274} |
| `x11vncPssKb` | {'int': 1274} |
| `xfcePanelPssKb` | {'int': 1274} |
| `xfwm4PssKb` | {'int': 1274} |
| `xvfbPssKb` | {'int': 1274} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 251} |
| `kind` | {'str': 251} |
| `source` | {'str': 251} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1274 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
