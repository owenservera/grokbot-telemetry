# sandbox_telemetry_parse — 2026-12-29 07:26:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1164390 lines=1662
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 751 |
| `process_role_sample` | 751 |
| `store_fuse_start` | 152 |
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
| `chromeBrowserPssKb` | {'int': 751} |
| `chromeGpuPssKb` | {'int': 751} |
| `chromeOtherPssKb` | {'int': 751} |
| `chromeProcesses` | {'int': 751} |
| `chromeProfiles` | {'int': 751} |
| `chromeRendererMaxPssKb` | {'int': 751} |
| `chromeRendererPssKb` | {'int': 751} |
| `chromeRenderers` | {'int': 751} |
| `chromeTabs` | {'int': 751} |
| `chromeTabsProbedProfiles` | {'int': 751} |
| `chromeUtilityPssKb` | {'int': 751} |
| `desktopPssKb` | {'int': 751} |
| `hostPssKb` | {'int': 751} |
| `initMode` | {'str': 751} |
| `kind` | {'str': 751} |
| `memAvailableKb` | {'int': 751} |
| `memTotalKb` | {'int': 751} |
| `memoryTuning` | {'bool': 751} |
| `otherPssKb` | {'int': 751} |
| `processes` | {'int': 751} |
| `pssFallbackProcesses` | {'int': 751} |
| `pssShmemKb` | {'int': 751} |
| `shmemKb` | {'int': 751} |
| `systemdProcesses` | {'int': 751} |
| `systemdPssKb` | {'int': 751} |
| `tmpfsDevShmKb` | {'int': 751} |
| `tmpfsOtherKb` | {'int': 751} |
| `tmpfsRunKb` | {'int': 751} |
| `tmpfsRunUserKb` | {'int': 751} |
| `tmpfsTailnetKb` | {'int': 751} |
| `tmpfsTotalUsedKb` | {'int': 751} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 751} |
| `boundedLogPssKb` | {'int': 751} |
| `boxNodeOtherPssKb` | {'int': 751} |
| `boxSystemPssKb` | {'int': 751} |
| `cookiePersistPssKb` | {'int': 751} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 751} |
| `desktopOtherPssKb` | {'int': 751} |
| `egressTunnelPssKb` | {'int': 751} |
| `execDaemonPrimaryPssKb` | {'int': 751} |
| `execDaemonWindowProcesses` | {'int': 751} |
| `execDaemonWindowPssKb` | {'int': 751} |
| `exitWatchPssKb` | {'int': 751} |
| `kind` | {'str': 751} |
| `memoryTuning` | {'bool': 751} |
| `memoryWatchPssKb` | {'int': 751} |
| `picomPssKb` | {'int': 751} |
| `playwrightServerPssKb` | {'int': 751} |
| `playwrightWorkerPssKb` | {'int': 751} |
| `sandHostPssKb` | {'int': 751} |
| `sessionSyncPssKb` | {'int': 751} |
| `storeFusePssKb` | {'int': 751} |
| `supervisorPssKb` | {'int': 751} |
| `systemdJournaldPssKb` | {'int': 751} |
| `systemdOtherPssKb` | {'int': 751} |
| `trustAnchorsPssKb` | {'int': 751} |
| `uaGovernorPssKb` | {'int': 751} |
| `unrecognizedNodeProcesses` | {'int': 751} |
| `unrecognizedNodePssKb` | {'int': 751} |
| `unrecognizedOtherPssKb` | {'int': 751} |
| `webBotAuthPssKb` | {'int': 751} |
| `websockifyPssKb` | {'int': 751} |
| `windowRouterPssKb` | {'int': 751} |
| `x11vncPssKb` | {'int': 751} |
| `xfcePanelPssKb` | {'int': 751} |
| `xfwm4PssKb` | {'int': 751} |
| `xvfbPssKb` | {'int': 751} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 152} |
| `kind` | {'str': 152} |
| `source` | {'str': 152} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=751 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
