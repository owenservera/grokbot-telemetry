# sandbox_telemetry_parse — 2026-12-28 21:21:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=470262 lines=678
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 303 |
| `process_role_sample` | 303 |
| `store_fuse_start` | 64 |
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
| `chromeBrowserPssKb` | {'int': 303} |
| `chromeGpuPssKb` | {'int': 303} |
| `chromeOtherPssKb` | {'int': 303} |
| `chromeProcesses` | {'int': 303} |
| `chromeProfiles` | {'int': 303} |
| `chromeRendererMaxPssKb` | {'int': 303} |
| `chromeRendererPssKb` | {'int': 303} |
| `chromeRenderers` | {'int': 303} |
| `chromeTabs` | {'int': 303} |
| `chromeTabsProbedProfiles` | {'int': 303} |
| `chromeUtilityPssKb` | {'int': 303} |
| `desktopPssKb` | {'int': 303} |
| `hostPssKb` | {'int': 303} |
| `initMode` | {'str': 303} |
| `kind` | {'str': 303} |
| `memAvailableKb` | {'int': 303} |
| `memTotalKb` | {'int': 303} |
| `memoryTuning` | {'bool': 303} |
| `otherPssKb` | {'int': 303} |
| `processes` | {'int': 303} |
| `pssFallbackProcesses` | {'int': 303} |
| `pssShmemKb` | {'int': 303} |
| `shmemKb` | {'int': 303} |
| `systemdProcesses` | {'int': 303} |
| `systemdPssKb` | {'int': 303} |
| `tmpfsDevShmKb` | {'int': 303} |
| `tmpfsOtherKb` | {'int': 303} |
| `tmpfsRunKb` | {'int': 303} |
| `tmpfsRunUserKb` | {'int': 303} |
| `tmpfsTailnetKb` | {'int': 303} |
| `tmpfsTotalUsedKb` | {'int': 303} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 303} |
| `boundedLogPssKb` | {'int': 303} |
| `boxNodeOtherPssKb` | {'int': 303} |
| `boxSystemPssKb` | {'int': 303} |
| `cookiePersistPssKb` | {'int': 303} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 303} |
| `desktopOtherPssKb` | {'int': 303} |
| `egressTunnelPssKb` | {'int': 303} |
| `execDaemonPrimaryPssKb` | {'int': 303} |
| `execDaemonWindowProcesses` | {'int': 303} |
| `execDaemonWindowPssKb` | {'int': 303} |
| `exitWatchPssKb` | {'int': 303} |
| `kind` | {'str': 303} |
| `memoryTuning` | {'bool': 303} |
| `memoryWatchPssKb` | {'int': 303} |
| `picomPssKb` | {'int': 303} |
| `playwrightServerPssKb` | {'int': 303} |
| `playwrightWorkerPssKb` | {'int': 303} |
| `sandHostPssKb` | {'int': 303} |
| `sessionSyncPssKb` | {'int': 303} |
| `storeFusePssKb` | {'int': 303} |
| `supervisorPssKb` | {'int': 303} |
| `systemdJournaldPssKb` | {'int': 303} |
| `systemdOtherPssKb` | {'int': 303} |
| `trustAnchorsPssKb` | {'int': 303} |
| `uaGovernorPssKb` | {'int': 303} |
| `unrecognizedNodeProcesses` | {'int': 303} |
| `unrecognizedNodePssKb` | {'int': 303} |
| `unrecognizedOtherPssKb` | {'int': 303} |
| `webBotAuthPssKb` | {'int': 303} |
| `websockifyPssKb` | {'int': 303} |
| `windowRouterPssKb` | {'int': 303} |
| `x11vncPssKb` | {'int': 303} |
| `xfcePanelPssKb` | {'int': 303} |
| `xfwm4PssKb` | {'int': 303} |
| `xvfbPssKb` | {'int': 303} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 64} |
| `kind` | {'str': 64} |
| `source` | {'str': 64} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=303 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
