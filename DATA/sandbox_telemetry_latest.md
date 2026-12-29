# sandbox_telemetry_parse — 2026-12-29 12:38:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1500347 lines=2138
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 968 |
| `process_role_sample` | 968 |
| `store_fuse_start` | 194 |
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
| `chromeBrowserPssKb` | {'int': 968} |
| `chromeGpuPssKb` | {'int': 968} |
| `chromeOtherPssKb` | {'int': 968} |
| `chromeProcesses` | {'int': 968} |
| `chromeProfiles` | {'int': 968} |
| `chromeRendererMaxPssKb` | {'int': 968} |
| `chromeRendererPssKb` | {'int': 968} |
| `chromeRenderers` | {'int': 968} |
| `chromeTabs` | {'int': 968} |
| `chromeTabsProbedProfiles` | {'int': 968} |
| `chromeUtilityPssKb` | {'int': 968} |
| `desktopPssKb` | {'int': 968} |
| `hostPssKb` | {'int': 968} |
| `initMode` | {'str': 968} |
| `kind` | {'str': 968} |
| `memAvailableKb` | {'int': 968} |
| `memTotalKb` | {'int': 968} |
| `memoryTuning` | {'bool': 968} |
| `otherPssKb` | {'int': 968} |
| `processes` | {'int': 968} |
| `pssFallbackProcesses` | {'int': 968} |
| `pssShmemKb` | {'int': 968} |
| `shmemKb` | {'int': 968} |
| `systemdProcesses` | {'int': 968} |
| `systemdPssKb` | {'int': 968} |
| `tmpfsDevShmKb` | {'int': 968} |
| `tmpfsOtherKb` | {'int': 968} |
| `tmpfsRunKb` | {'int': 968} |
| `tmpfsRunUserKb` | {'int': 968} |
| `tmpfsTailnetKb` | {'int': 968} |
| `tmpfsTotalUsedKb` | {'int': 968} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 968} |
| `boundedLogPssKb` | {'int': 968} |
| `boxNodeOtherPssKb` | {'int': 968} |
| `boxSystemPssKb` | {'int': 968} |
| `cookiePersistPssKb` | {'int': 968} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 968} |
| `desktopOtherPssKb` | {'int': 968} |
| `egressTunnelPssKb` | {'int': 968} |
| `execDaemonPrimaryPssKb` | {'int': 968} |
| `execDaemonWindowProcesses` | {'int': 968} |
| `execDaemonWindowPssKb` | {'int': 968} |
| `exitWatchPssKb` | {'int': 968} |
| `kind` | {'str': 968} |
| `memoryTuning` | {'bool': 968} |
| `memoryWatchPssKb` | {'int': 968} |
| `picomPssKb` | {'int': 968} |
| `playwrightServerPssKb` | {'int': 968} |
| `playwrightWorkerPssKb` | {'int': 968} |
| `sandHostPssKb` | {'int': 968} |
| `sessionSyncPssKb` | {'int': 968} |
| `storeFusePssKb` | {'int': 968} |
| `supervisorPssKb` | {'int': 968} |
| `systemdJournaldPssKb` | {'int': 968} |
| `systemdOtherPssKb` | {'int': 968} |
| `trustAnchorsPssKb` | {'int': 968} |
| `uaGovernorPssKb` | {'int': 968} |
| `unrecognizedNodeProcesses` | {'int': 968} |
| `unrecognizedNodePssKb` | {'int': 968} |
| `unrecognizedOtherPssKb` | {'int': 968} |
| `webBotAuthPssKb` | {'int': 968} |
| `websockifyPssKb` | {'int': 968} |
| `windowRouterPssKb` | {'int': 968} |
| `x11vncPssKb` | {'int': 968} |
| `xfcePanelPssKb` | {'int': 968} |
| `xfwm4PssKb` | {'int': 968} |
| `xvfbPssKb` | {'int': 968} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 194} |
| `kind` | {'str': 194} |
| `source` | {'str': 194} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=968 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
