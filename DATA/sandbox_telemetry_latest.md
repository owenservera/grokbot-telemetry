# sandbox_telemetry_parse — 2026-12-28 23:42:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=642159 lines=921
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 414 |
| `process_role_sample` | 414 |
| `store_fuse_start` | 85 |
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
| `chromeBrowserPssKb` | {'int': 414} |
| `chromeGpuPssKb` | {'int': 414} |
| `chromeOtherPssKb` | {'int': 414} |
| `chromeProcesses` | {'int': 414} |
| `chromeProfiles` | {'int': 414} |
| `chromeRendererMaxPssKb` | {'int': 414} |
| `chromeRendererPssKb` | {'int': 414} |
| `chromeRenderers` | {'int': 414} |
| `chromeTabs` | {'int': 414} |
| `chromeTabsProbedProfiles` | {'int': 414} |
| `chromeUtilityPssKb` | {'int': 414} |
| `desktopPssKb` | {'int': 414} |
| `hostPssKb` | {'int': 414} |
| `initMode` | {'str': 414} |
| `kind` | {'str': 414} |
| `memAvailableKb` | {'int': 414} |
| `memTotalKb` | {'int': 414} |
| `memoryTuning` | {'bool': 414} |
| `otherPssKb` | {'int': 414} |
| `processes` | {'int': 414} |
| `pssFallbackProcesses` | {'int': 414} |
| `pssShmemKb` | {'int': 414} |
| `shmemKb` | {'int': 414} |
| `systemdProcesses` | {'int': 414} |
| `systemdPssKb` | {'int': 414} |
| `tmpfsDevShmKb` | {'int': 414} |
| `tmpfsOtherKb` | {'int': 414} |
| `tmpfsRunKb` | {'int': 414} |
| `tmpfsRunUserKb` | {'int': 414} |
| `tmpfsTailnetKb` | {'int': 414} |
| `tmpfsTotalUsedKb` | {'int': 414} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 414} |
| `boundedLogPssKb` | {'int': 414} |
| `boxNodeOtherPssKb` | {'int': 414} |
| `boxSystemPssKb` | {'int': 414} |
| `cookiePersistPssKb` | {'int': 414} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 414} |
| `desktopOtherPssKb` | {'int': 414} |
| `egressTunnelPssKb` | {'int': 414} |
| `execDaemonPrimaryPssKb` | {'int': 414} |
| `execDaemonWindowProcesses` | {'int': 414} |
| `execDaemonWindowPssKb` | {'int': 414} |
| `exitWatchPssKb` | {'int': 414} |
| `kind` | {'str': 414} |
| `memoryTuning` | {'bool': 414} |
| `memoryWatchPssKb` | {'int': 414} |
| `picomPssKb` | {'int': 414} |
| `playwrightServerPssKb` | {'int': 414} |
| `playwrightWorkerPssKb` | {'int': 414} |
| `sandHostPssKb` | {'int': 414} |
| `sessionSyncPssKb` | {'int': 414} |
| `storeFusePssKb` | {'int': 414} |
| `supervisorPssKb` | {'int': 414} |
| `systemdJournaldPssKb` | {'int': 414} |
| `systemdOtherPssKb` | {'int': 414} |
| `trustAnchorsPssKb` | {'int': 414} |
| `uaGovernorPssKb` | {'int': 414} |
| `unrecognizedNodeProcesses` | {'int': 414} |
| `unrecognizedNodePssKb` | {'int': 414} |
| `unrecognizedOtherPssKb` | {'int': 414} |
| `webBotAuthPssKb` | {'int': 414} |
| `websockifyPssKb` | {'int': 414} |
| `windowRouterPssKb` | {'int': 414} |
| `x11vncPssKb` | {'int': 414} |
| `xfcePanelPssKb` | {'int': 414} |
| `xfwm4PssKb` | {'int': 414} |
| `xvfbPssKb` | {'int': 414} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 85} |
| `kind` | {'str': 85} |
| `source` | {'str': 85} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=414 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
