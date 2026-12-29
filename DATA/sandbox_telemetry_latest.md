# sandbox_telemetry_parse — 2026-12-29 12:25:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1484865 lines=2116
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 958 |
| `process_role_sample` | 958 |
| `store_fuse_start` | 192 |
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
| `chromeBrowserPssKb` | {'int': 958} |
| `chromeGpuPssKb` | {'int': 958} |
| `chromeOtherPssKb` | {'int': 958} |
| `chromeProcesses` | {'int': 958} |
| `chromeProfiles` | {'int': 958} |
| `chromeRendererMaxPssKb` | {'int': 958} |
| `chromeRendererPssKb` | {'int': 958} |
| `chromeRenderers` | {'int': 958} |
| `chromeTabs` | {'int': 958} |
| `chromeTabsProbedProfiles` | {'int': 958} |
| `chromeUtilityPssKb` | {'int': 958} |
| `desktopPssKb` | {'int': 958} |
| `hostPssKb` | {'int': 958} |
| `initMode` | {'str': 958} |
| `kind` | {'str': 958} |
| `memAvailableKb` | {'int': 958} |
| `memTotalKb` | {'int': 958} |
| `memoryTuning` | {'bool': 958} |
| `otherPssKb` | {'int': 958} |
| `processes` | {'int': 958} |
| `pssFallbackProcesses` | {'int': 958} |
| `pssShmemKb` | {'int': 958} |
| `shmemKb` | {'int': 958} |
| `systemdProcesses` | {'int': 958} |
| `systemdPssKb` | {'int': 958} |
| `tmpfsDevShmKb` | {'int': 958} |
| `tmpfsOtherKb` | {'int': 958} |
| `tmpfsRunKb` | {'int': 958} |
| `tmpfsRunUserKb` | {'int': 958} |
| `tmpfsTailnetKb` | {'int': 958} |
| `tmpfsTotalUsedKb` | {'int': 958} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 958} |
| `boundedLogPssKb` | {'int': 958} |
| `boxNodeOtherPssKb` | {'int': 958} |
| `boxSystemPssKb` | {'int': 958} |
| `cookiePersistPssKb` | {'int': 958} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 958} |
| `desktopOtherPssKb` | {'int': 958} |
| `egressTunnelPssKb` | {'int': 958} |
| `execDaemonPrimaryPssKb` | {'int': 958} |
| `execDaemonWindowProcesses` | {'int': 958} |
| `execDaemonWindowPssKb` | {'int': 958} |
| `exitWatchPssKb` | {'int': 958} |
| `kind` | {'str': 958} |
| `memoryTuning` | {'bool': 958} |
| `memoryWatchPssKb` | {'int': 958} |
| `picomPssKb` | {'int': 958} |
| `playwrightServerPssKb` | {'int': 958} |
| `playwrightWorkerPssKb` | {'int': 958} |
| `sandHostPssKb` | {'int': 958} |
| `sessionSyncPssKb` | {'int': 958} |
| `storeFusePssKb` | {'int': 958} |
| `supervisorPssKb` | {'int': 958} |
| `systemdJournaldPssKb` | {'int': 958} |
| `systemdOtherPssKb` | {'int': 958} |
| `trustAnchorsPssKb` | {'int': 958} |
| `uaGovernorPssKb` | {'int': 958} |
| `unrecognizedNodeProcesses` | {'int': 958} |
| `unrecognizedNodePssKb` | {'int': 958} |
| `unrecognizedOtherPssKb` | {'int': 958} |
| `webBotAuthPssKb` | {'int': 958} |
| `websockifyPssKb` | {'int': 958} |
| `windowRouterPssKb` | {'int': 958} |
| `x11vncPssKb` | {'int': 958} |
| `xfcePanelPssKb` | {'int': 958} |
| `xfwm4PssKb` | {'int': 958} |
| `xvfbPssKb` | {'int': 958} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 192} |
| `kind` | {'str': 192} |
| `source` | {'str': 192} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=958 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
