# sandbox_telemetry_parse — 2026-12-29 15:17:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1658702 lines=2369
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1070 |
| `process_role_sample` | 1070 |
| `store_fuse_start` | 221 |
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
| `chromeBrowserPssKb` | {'int': 1070} |
| `chromeGpuPssKb` | {'int': 1070} |
| `chromeOtherPssKb` | {'int': 1070} |
| `chromeProcesses` | {'int': 1070} |
| `chromeProfiles` | {'int': 1070} |
| `chromeRendererMaxPssKb` | {'int': 1070} |
| `chromeRendererPssKb` | {'int': 1070} |
| `chromeRenderers` | {'int': 1070} |
| `chromeTabs` | {'int': 1070} |
| `chromeTabsProbedProfiles` | {'int': 1070} |
| `chromeUtilityPssKb` | {'int': 1070} |
| `desktopPssKb` | {'int': 1070} |
| `hostPssKb` | {'int': 1070} |
| `initMode` | {'str': 1070} |
| `kind` | {'str': 1070} |
| `memAvailableKb` | {'int': 1070} |
| `memTotalKb` | {'int': 1070} |
| `memoryTuning` | {'bool': 1070} |
| `otherPssKb` | {'int': 1070} |
| `processes` | {'int': 1070} |
| `pssFallbackProcesses` | {'int': 1070} |
| `pssShmemKb` | {'int': 1070} |
| `shmemKb` | {'int': 1070} |
| `systemdProcesses` | {'int': 1070} |
| `systemdPssKb` | {'int': 1070} |
| `tmpfsDevShmKb` | {'int': 1070} |
| `tmpfsOtherKb` | {'int': 1070} |
| `tmpfsRunKb` | {'int': 1070} |
| `tmpfsRunUserKb` | {'int': 1070} |
| `tmpfsTailnetKb` | {'int': 1070} |
| `tmpfsTotalUsedKb` | {'int': 1070} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1070} |
| `boundedLogPssKb` | {'int': 1070} |
| `boxNodeOtherPssKb` | {'int': 1070} |
| `boxSystemPssKb` | {'int': 1070} |
| `cookiePersistPssKb` | {'int': 1070} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1070} |
| `desktopOtherPssKb` | {'int': 1070} |
| `egressTunnelPssKb` | {'int': 1070} |
| `execDaemonPrimaryPssKb` | {'int': 1070} |
| `execDaemonWindowProcesses` | {'int': 1070} |
| `execDaemonWindowPssKb` | {'int': 1070} |
| `exitWatchPssKb` | {'int': 1070} |
| `kind` | {'str': 1070} |
| `memoryTuning` | {'bool': 1070} |
| `memoryWatchPssKb` | {'int': 1070} |
| `picomPssKb` | {'int': 1070} |
| `playwrightServerPssKb` | {'int': 1070} |
| `playwrightWorkerPssKb` | {'int': 1070} |
| `sandHostPssKb` | {'int': 1070} |
| `sessionSyncPssKb` | {'int': 1070} |
| `storeFusePssKb` | {'int': 1070} |
| `supervisorPssKb` | {'int': 1070} |
| `systemdJournaldPssKb` | {'int': 1070} |
| `systemdOtherPssKb` | {'int': 1070} |
| `trustAnchorsPssKb` | {'int': 1070} |
| `uaGovernorPssKb` | {'int': 1070} |
| `unrecognizedNodeProcesses` | {'int': 1070} |
| `unrecognizedNodePssKb` | {'int': 1070} |
| `unrecognizedOtherPssKb` | {'int': 1070} |
| `webBotAuthPssKb` | {'int': 1070} |
| `websockifyPssKb` | {'int': 1070} |
| `windowRouterPssKb` | {'int': 1070} |
| `x11vncPssKb` | {'int': 1070} |
| `xfcePanelPssKb` | {'int': 1070} |
| `xfwm4PssKb` | {'int': 1070} |
| `xvfbPssKb` | {'int': 1070} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 221} |
| `kind` | {'str': 221} |
| `source` | {'str': 221} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1070 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
