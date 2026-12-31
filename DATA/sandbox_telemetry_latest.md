# sandbox_telemetry_parse — 2026-12-31 14:14:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4766657 lines=6784
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3076 |
| `process_role_sample` | 3076 |
| `store_fuse_start` | 620 |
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
| `chromeBrowserPssKb` | {'int': 3076} |
| `chromeGpuPssKb` | {'int': 3076} |
| `chromeOtherPssKb` | {'int': 3076} |
| `chromeProcesses` | {'int': 3076} |
| `chromeProfiles` | {'int': 3076} |
| `chromeRendererMaxPssKb` | {'int': 3076} |
| `chromeRendererPssKb` | {'int': 3076} |
| `chromeRenderers` | {'int': 3076} |
| `chromeTabs` | {'int': 3076} |
| `chromeTabsProbedProfiles` | {'int': 3076} |
| `chromeUtilityPssKb` | {'int': 3076} |
| `desktopPssKb` | {'int': 3076} |
| `hostPssKb` | {'int': 3076} |
| `initMode` | {'str': 3076} |
| `kind` | {'str': 3076} |
| `memAvailableKb` | {'int': 3076} |
| `memTotalKb` | {'int': 3076} |
| `memoryTuning` | {'bool': 3076} |
| `otherPssKb` | {'int': 3076} |
| `processes` | {'int': 3076} |
| `pssFallbackProcesses` | {'int': 3076} |
| `pssShmemKb` | {'int': 3076} |
| `shmemKb` | {'int': 3076} |
| `systemdProcesses` | {'int': 3076} |
| `systemdPssKb` | {'int': 3076} |
| `tmpfsDevShmKb` | {'int': 3076} |
| `tmpfsOtherKb` | {'int': 3076} |
| `tmpfsRunKb` | {'int': 3076} |
| `tmpfsRunUserKb` | {'int': 3076} |
| `tmpfsTailnetKb` | {'int': 3076} |
| `tmpfsTotalUsedKb` | {'int': 3076} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3076} |
| `boundedLogPssKb` | {'int': 3076} |
| `boxNodeOtherPssKb` | {'int': 3076} |
| `boxSystemPssKb` | {'int': 3076} |
| `cookiePersistPssKb` | {'int': 3076} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3076} |
| `desktopOtherPssKb` | {'int': 3076} |
| `egressTunnelPssKb` | {'int': 3076} |
| `execDaemonPrimaryPssKb` | {'int': 3076} |
| `execDaemonWindowProcesses` | {'int': 3076} |
| `execDaemonWindowPssKb` | {'int': 3076} |
| `exitWatchPssKb` | {'int': 3076} |
| `kind` | {'str': 3076} |
| `memoryTuning` | {'bool': 3076} |
| `memoryWatchPssKb` | {'int': 3076} |
| `picomPssKb` | {'int': 3076} |
| `playwrightServerPssKb` | {'int': 3076} |
| `playwrightWorkerPssKb` | {'int': 3076} |
| `sandHostPssKb` | {'int': 3076} |
| `sessionSyncPssKb` | {'int': 3076} |
| `storeFusePssKb` | {'int': 3076} |
| `supervisorPssKb` | {'int': 3076} |
| `systemdJournaldPssKb` | {'int': 3076} |
| `systemdOtherPssKb` | {'int': 3076} |
| `trustAnchorsPssKb` | {'int': 3076} |
| `uaGovernorPssKb` | {'int': 3076} |
| `unrecognizedNodeProcesses` | {'int': 3076} |
| `unrecognizedNodePssKb` | {'int': 3076} |
| `unrecognizedOtherPssKb` | {'int': 3076} |
| `webBotAuthPssKb` | {'int': 3076} |
| `websockifyPssKb` | {'int': 3076} |
| `windowRouterPssKb` | {'int': 3076} |
| `x11vncPssKb` | {'int': 3076} |
| `xfcePanelPssKb` | {'int': 3076} |
| `xfwm4PssKb` | {'int': 3076} |
| `xvfbPssKb` | {'int': 3076} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 620} |
| `kind` | {'str': 620} |
| `source` | {'str': 620} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3076 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
