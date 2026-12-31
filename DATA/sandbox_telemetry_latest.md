# sandbox_telemetry_parse — 2026-12-31 18:14:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5018604 lines=7154
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3238 |
| `process_role_sample` | 3238 |
| `store_fuse_start` | 666 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3238} |
| `chromeGpuPssKb` | {'int': 3238} |
| `chromeOtherPssKb` | {'int': 3238} |
| `chromeProcesses` | {'int': 3238} |
| `chromeProfiles` | {'int': 3238} |
| `chromeRendererMaxPssKb` | {'int': 3238} |
| `chromeRendererPssKb` | {'int': 3238} |
| `chromeRenderers` | {'int': 3238} |
| `chromeTabs` | {'int': 3238} |
| `chromeTabsProbedProfiles` | {'int': 3238} |
| `chromeUtilityPssKb` | {'int': 3238} |
| `desktopPssKb` | {'int': 3238} |
| `hostPssKb` | {'int': 3238} |
| `initMode` | {'str': 3238} |
| `kind` | {'str': 3238} |
| `memAvailableKb` | {'int': 3238} |
| `memTotalKb` | {'int': 3238} |
| `memoryTuning` | {'bool': 3238} |
| `otherPssKb` | {'int': 3238} |
| `processes` | {'int': 3238} |
| `pssFallbackProcesses` | {'int': 3238} |
| `pssShmemKb` | {'int': 3238} |
| `shmemKb` | {'int': 3238} |
| `systemdProcesses` | {'int': 3238} |
| `systemdPssKb` | {'int': 3238} |
| `tmpfsDevShmKb` | {'int': 3238} |
| `tmpfsOtherKb` | {'int': 3238} |
| `tmpfsRunKb` | {'int': 3238} |
| `tmpfsRunUserKb` | {'int': 3238} |
| `tmpfsTailnetKb` | {'int': 3238} |
| `tmpfsTotalUsedKb` | {'int': 3238} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3238} |
| `boundedLogPssKb` | {'int': 3238} |
| `boxNodeOtherPssKb` | {'int': 3238} |
| `boxSystemPssKb` | {'int': 3238} |
| `cookiePersistPssKb` | {'int': 3238} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3238} |
| `desktopOtherPssKb` | {'int': 3238} |
| `egressTunnelPssKb` | {'int': 3238} |
| `execDaemonPrimaryPssKb` | {'int': 3238} |
| `execDaemonWindowProcesses` | {'int': 3238} |
| `execDaemonWindowPssKb` | {'int': 3238} |
| `exitWatchPssKb` | {'int': 3238} |
| `kind` | {'str': 3238} |
| `memoryTuning` | {'bool': 3238} |
| `memoryWatchPssKb` | {'int': 3238} |
| `picomPssKb` | {'int': 3238} |
| `playwrightServerPssKb` | {'int': 3238} |
| `playwrightWorkerPssKb` | {'int': 3238} |
| `sandHostPssKb` | {'int': 3238} |
| `sessionSyncPssKb` | {'int': 3238} |
| `storeFusePssKb` | {'int': 3238} |
| `supervisorPssKb` | {'int': 3238} |
| `systemdJournaldPssKb` | {'int': 3238} |
| `systemdOtherPssKb` | {'int': 3238} |
| `trustAnchorsPssKb` | {'int': 3238} |
| `uaGovernorPssKb` | {'int': 3238} |
| `unrecognizedNodeProcesses` | {'int': 3238} |
| `unrecognizedNodePssKb` | {'int': 3238} |
| `unrecognizedOtherPssKb` | {'int': 3238} |
| `webBotAuthPssKb` | {'int': 3238} |
| `websockifyPssKb` | {'int': 3238} |
| `windowRouterPssKb` | {'int': 3238} |
| `x11vncPssKb` | {'int': 3238} |
| `xfcePanelPssKb` | {'int': 3238} |
| `xfwm4PssKb` | {'int': 3238} |
| `xvfbPssKb` | {'int': 3238} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 666} |
| `kind` | {'str': 666} |
| `source` | {'str': 666} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3238 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
