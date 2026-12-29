# sandbox_telemetry_parse — 2026-12-29 17:19:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1805466 lines=2573
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1165 |
| `process_role_sample` | 1165 |
| `store_fuse_start` | 235 |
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
| `chromeBrowserPssKb` | {'int': 1165} |
| `chromeGpuPssKb` | {'int': 1165} |
| `chromeOtherPssKb` | {'int': 1165} |
| `chromeProcesses` | {'int': 1165} |
| `chromeProfiles` | {'int': 1165} |
| `chromeRendererMaxPssKb` | {'int': 1165} |
| `chromeRendererPssKb` | {'int': 1165} |
| `chromeRenderers` | {'int': 1165} |
| `chromeTabs` | {'int': 1165} |
| `chromeTabsProbedProfiles` | {'int': 1165} |
| `chromeUtilityPssKb` | {'int': 1165} |
| `desktopPssKb` | {'int': 1165} |
| `hostPssKb` | {'int': 1165} |
| `initMode` | {'str': 1165} |
| `kind` | {'str': 1165} |
| `memAvailableKb` | {'int': 1165} |
| `memTotalKb` | {'int': 1165} |
| `memoryTuning` | {'bool': 1165} |
| `otherPssKb` | {'int': 1165} |
| `processes` | {'int': 1165} |
| `pssFallbackProcesses` | {'int': 1165} |
| `pssShmemKb` | {'int': 1165} |
| `shmemKb` | {'int': 1165} |
| `systemdProcesses` | {'int': 1165} |
| `systemdPssKb` | {'int': 1165} |
| `tmpfsDevShmKb` | {'int': 1165} |
| `tmpfsOtherKb` | {'int': 1165} |
| `tmpfsRunKb` | {'int': 1165} |
| `tmpfsRunUserKb` | {'int': 1165} |
| `tmpfsTailnetKb` | {'int': 1165} |
| `tmpfsTotalUsedKb` | {'int': 1165} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1165} |
| `boundedLogPssKb` | {'int': 1165} |
| `boxNodeOtherPssKb` | {'int': 1165} |
| `boxSystemPssKb` | {'int': 1165} |
| `cookiePersistPssKb` | {'int': 1165} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1165} |
| `desktopOtherPssKb` | {'int': 1165} |
| `egressTunnelPssKb` | {'int': 1165} |
| `execDaemonPrimaryPssKb` | {'int': 1165} |
| `execDaemonWindowProcesses` | {'int': 1165} |
| `execDaemonWindowPssKb` | {'int': 1165} |
| `exitWatchPssKb` | {'int': 1165} |
| `kind` | {'str': 1165} |
| `memoryTuning` | {'bool': 1165} |
| `memoryWatchPssKb` | {'int': 1165} |
| `picomPssKb` | {'int': 1165} |
| `playwrightServerPssKb` | {'int': 1165} |
| `playwrightWorkerPssKb` | {'int': 1165} |
| `sandHostPssKb` | {'int': 1165} |
| `sessionSyncPssKb` | {'int': 1165} |
| `storeFusePssKb` | {'int': 1165} |
| `supervisorPssKb` | {'int': 1165} |
| `systemdJournaldPssKb` | {'int': 1165} |
| `systemdOtherPssKb` | {'int': 1165} |
| `trustAnchorsPssKb` | {'int': 1165} |
| `uaGovernorPssKb` | {'int': 1165} |
| `unrecognizedNodeProcesses` | {'int': 1165} |
| `unrecognizedNodePssKb` | {'int': 1165} |
| `unrecognizedOtherPssKb` | {'int': 1165} |
| `webBotAuthPssKb` | {'int': 1165} |
| `websockifyPssKb` | {'int': 1165} |
| `windowRouterPssKb` | {'int': 1165} |
| `x11vncPssKb` | {'int': 1165} |
| `xfcePanelPssKb` | {'int': 1165} |
| `xfwm4PssKb` | {'int': 1165} |
| `xvfbPssKb` | {'int': 1165} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 235} |
| `kind` | {'str': 235} |
| `source` | {'str': 235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1165 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
