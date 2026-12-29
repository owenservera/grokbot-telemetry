# sandbox_telemetry_parse — 2026-12-29 08:28:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1218671 lines=1740
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 786 |
| `process_role_sample` | 786 |
| `store_fuse_start` | 160 |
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
| `chromeBrowserPssKb` | {'int': 786} |
| `chromeGpuPssKb` | {'int': 786} |
| `chromeOtherPssKb` | {'int': 786} |
| `chromeProcesses` | {'int': 786} |
| `chromeProfiles` | {'int': 786} |
| `chromeRendererMaxPssKb` | {'int': 786} |
| `chromeRendererPssKb` | {'int': 786} |
| `chromeRenderers` | {'int': 786} |
| `chromeTabs` | {'int': 786} |
| `chromeTabsProbedProfiles` | {'int': 786} |
| `chromeUtilityPssKb` | {'int': 786} |
| `desktopPssKb` | {'int': 786} |
| `hostPssKb` | {'int': 786} |
| `initMode` | {'str': 786} |
| `kind` | {'str': 786} |
| `memAvailableKb` | {'int': 786} |
| `memTotalKb` | {'int': 786} |
| `memoryTuning` | {'bool': 786} |
| `otherPssKb` | {'int': 786} |
| `processes` | {'int': 786} |
| `pssFallbackProcesses` | {'int': 786} |
| `pssShmemKb` | {'int': 786} |
| `shmemKb` | {'int': 786} |
| `systemdProcesses` | {'int': 786} |
| `systemdPssKb` | {'int': 786} |
| `tmpfsDevShmKb` | {'int': 786} |
| `tmpfsOtherKb` | {'int': 786} |
| `tmpfsRunKb` | {'int': 786} |
| `tmpfsRunUserKb` | {'int': 786} |
| `tmpfsTailnetKb` | {'int': 786} |
| `tmpfsTotalUsedKb` | {'int': 786} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 786} |
| `boundedLogPssKb` | {'int': 786} |
| `boxNodeOtherPssKb` | {'int': 786} |
| `boxSystemPssKb` | {'int': 786} |
| `cookiePersistPssKb` | {'int': 786} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 786} |
| `desktopOtherPssKb` | {'int': 786} |
| `egressTunnelPssKb` | {'int': 786} |
| `execDaemonPrimaryPssKb` | {'int': 786} |
| `execDaemonWindowProcesses` | {'int': 786} |
| `execDaemonWindowPssKb` | {'int': 786} |
| `exitWatchPssKb` | {'int': 786} |
| `kind` | {'str': 786} |
| `memoryTuning` | {'bool': 786} |
| `memoryWatchPssKb` | {'int': 786} |
| `picomPssKb` | {'int': 786} |
| `playwrightServerPssKb` | {'int': 786} |
| `playwrightWorkerPssKb` | {'int': 786} |
| `sandHostPssKb` | {'int': 786} |
| `sessionSyncPssKb` | {'int': 786} |
| `storeFusePssKb` | {'int': 786} |
| `supervisorPssKb` | {'int': 786} |
| `systemdJournaldPssKb` | {'int': 786} |
| `systemdOtherPssKb` | {'int': 786} |
| `trustAnchorsPssKb` | {'int': 786} |
| `uaGovernorPssKb` | {'int': 786} |
| `unrecognizedNodeProcesses` | {'int': 786} |
| `unrecognizedNodePssKb` | {'int': 786} |
| `unrecognizedOtherPssKb` | {'int': 786} |
| `webBotAuthPssKb` | {'int': 786} |
| `websockifyPssKb` | {'int': 786} |
| `windowRouterPssKb` | {'int': 786} |
| `x11vncPssKb` | {'int': 786} |
| `xfcePanelPssKb` | {'int': 786} |
| `xfwm4PssKb` | {'int': 786} |
| `xvfbPssKb` | {'int': 786} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 160} |
| `kind` | {'str': 160} |
| `source` | {'str': 160} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=786 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
