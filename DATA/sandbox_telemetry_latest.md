# sandbox_telemetry_parse — 2026-12-30 13:44:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3177169 lines=4509
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2051 |
| `process_role_sample` | 2051 |
| `store_fuse_start` | 399 |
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
| `chromeBrowserPssKb` | {'int': 2051} |
| `chromeGpuPssKb` | {'int': 2051} |
| `chromeOtherPssKb` | {'int': 2051} |
| `chromeProcesses` | {'int': 2051} |
| `chromeProfiles` | {'int': 2051} |
| `chromeRendererMaxPssKb` | {'int': 2051} |
| `chromeRendererPssKb` | {'int': 2051} |
| `chromeRenderers` | {'int': 2051} |
| `chromeTabs` | {'int': 2051} |
| `chromeTabsProbedProfiles` | {'int': 2051} |
| `chromeUtilityPssKb` | {'int': 2051} |
| `desktopPssKb` | {'int': 2051} |
| `hostPssKb` | {'int': 2051} |
| `initMode` | {'str': 2051} |
| `kind` | {'str': 2051} |
| `memAvailableKb` | {'int': 2051} |
| `memTotalKb` | {'int': 2051} |
| `memoryTuning` | {'bool': 2051} |
| `otherPssKb` | {'int': 2051} |
| `processes` | {'int': 2051} |
| `pssFallbackProcesses` | {'int': 2051} |
| `pssShmemKb` | {'int': 2051} |
| `shmemKb` | {'int': 2051} |
| `systemdProcesses` | {'int': 2051} |
| `systemdPssKb` | {'int': 2051} |
| `tmpfsDevShmKb` | {'int': 2051} |
| `tmpfsOtherKb` | {'int': 2051} |
| `tmpfsRunKb` | {'int': 2051} |
| `tmpfsRunUserKb` | {'int': 2051} |
| `tmpfsTailnetKb` | {'int': 2051} |
| `tmpfsTotalUsedKb` | {'int': 2051} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2051} |
| `boundedLogPssKb` | {'int': 2051} |
| `boxNodeOtherPssKb` | {'int': 2051} |
| `boxSystemPssKb` | {'int': 2051} |
| `cookiePersistPssKb` | {'int': 2051} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2051} |
| `desktopOtherPssKb` | {'int': 2051} |
| `egressTunnelPssKb` | {'int': 2051} |
| `execDaemonPrimaryPssKb` | {'int': 2051} |
| `execDaemonWindowProcesses` | {'int': 2051} |
| `execDaemonWindowPssKb` | {'int': 2051} |
| `exitWatchPssKb` | {'int': 2051} |
| `kind` | {'str': 2051} |
| `memoryTuning` | {'bool': 2051} |
| `memoryWatchPssKb` | {'int': 2051} |
| `picomPssKb` | {'int': 2051} |
| `playwrightServerPssKb` | {'int': 2051} |
| `playwrightWorkerPssKb` | {'int': 2051} |
| `sandHostPssKb` | {'int': 2051} |
| `sessionSyncPssKb` | {'int': 2051} |
| `storeFusePssKb` | {'int': 2051} |
| `supervisorPssKb` | {'int': 2051} |
| `systemdJournaldPssKb` | {'int': 2051} |
| `systemdOtherPssKb` | {'int': 2051} |
| `trustAnchorsPssKb` | {'int': 2051} |
| `uaGovernorPssKb` | {'int': 2051} |
| `unrecognizedNodeProcesses` | {'int': 2051} |
| `unrecognizedNodePssKb` | {'int': 2051} |
| `unrecognizedOtherPssKb` | {'int': 2051} |
| `webBotAuthPssKb` | {'int': 2051} |
| `websockifyPssKb` | {'int': 2051} |
| `windowRouterPssKb` | {'int': 2051} |
| `x11vncPssKb` | {'int': 2051} |
| `xfcePanelPssKb` | {'int': 2051} |
| `xfwm4PssKb` | {'int': 2051} |
| `xvfbPssKb` | {'int': 2051} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 399} |
| `kind` | {'str': 399} |
| `source` | {'str': 399} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2051 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
