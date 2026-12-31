# sandbox_telemetry_parse — 2026-12-31 17:34:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4982717 lines=7100
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3215 |
| `process_role_sample` | 3215 |
| `store_fuse_start` | 658 |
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
| `chromeBrowserPssKb` | {'int': 3215} |
| `chromeGpuPssKb` | {'int': 3215} |
| `chromeOtherPssKb` | {'int': 3215} |
| `chromeProcesses` | {'int': 3215} |
| `chromeProfiles` | {'int': 3215} |
| `chromeRendererMaxPssKb` | {'int': 3215} |
| `chromeRendererPssKb` | {'int': 3215} |
| `chromeRenderers` | {'int': 3215} |
| `chromeTabs` | {'int': 3215} |
| `chromeTabsProbedProfiles` | {'int': 3215} |
| `chromeUtilityPssKb` | {'int': 3215} |
| `desktopPssKb` | {'int': 3215} |
| `hostPssKb` | {'int': 3215} |
| `initMode` | {'str': 3215} |
| `kind` | {'str': 3215} |
| `memAvailableKb` | {'int': 3215} |
| `memTotalKb` | {'int': 3215} |
| `memoryTuning` | {'bool': 3215} |
| `otherPssKb` | {'int': 3215} |
| `processes` | {'int': 3215} |
| `pssFallbackProcesses` | {'int': 3215} |
| `pssShmemKb` | {'int': 3215} |
| `shmemKb` | {'int': 3215} |
| `systemdProcesses` | {'int': 3215} |
| `systemdPssKb` | {'int': 3215} |
| `tmpfsDevShmKb` | {'int': 3215} |
| `tmpfsOtherKb` | {'int': 3215} |
| `tmpfsRunKb` | {'int': 3215} |
| `tmpfsRunUserKb` | {'int': 3215} |
| `tmpfsTailnetKb` | {'int': 3215} |
| `tmpfsTotalUsedKb` | {'int': 3215} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3215} |
| `boundedLogPssKb` | {'int': 3215} |
| `boxNodeOtherPssKb` | {'int': 3215} |
| `boxSystemPssKb` | {'int': 3215} |
| `cookiePersistPssKb` | {'int': 3215} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3215} |
| `desktopOtherPssKb` | {'int': 3215} |
| `egressTunnelPssKb` | {'int': 3215} |
| `execDaemonPrimaryPssKb` | {'int': 3215} |
| `execDaemonWindowProcesses` | {'int': 3215} |
| `execDaemonWindowPssKb` | {'int': 3215} |
| `exitWatchPssKb` | {'int': 3215} |
| `kind` | {'str': 3215} |
| `memoryTuning` | {'bool': 3215} |
| `memoryWatchPssKb` | {'int': 3215} |
| `picomPssKb` | {'int': 3215} |
| `playwrightServerPssKb` | {'int': 3215} |
| `playwrightWorkerPssKb` | {'int': 3215} |
| `sandHostPssKb` | {'int': 3215} |
| `sessionSyncPssKb` | {'int': 3215} |
| `storeFusePssKb` | {'int': 3215} |
| `supervisorPssKb` | {'int': 3215} |
| `systemdJournaldPssKb` | {'int': 3215} |
| `systemdOtherPssKb` | {'int': 3215} |
| `trustAnchorsPssKb` | {'int': 3215} |
| `uaGovernorPssKb` | {'int': 3215} |
| `unrecognizedNodeProcesses` | {'int': 3215} |
| `unrecognizedNodePssKb` | {'int': 3215} |
| `unrecognizedOtherPssKb` | {'int': 3215} |
| `webBotAuthPssKb` | {'int': 3215} |
| `websockifyPssKb` | {'int': 3215} |
| `windowRouterPssKb` | {'int': 3215} |
| `x11vncPssKb` | {'int': 3215} |
| `xfcePanelPssKb` | {'int': 3215} |
| `xfwm4PssKb` | {'int': 3215} |
| `xvfbPssKb` | {'int': 3215} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 658} |
| `kind` | {'str': 658} |
| `source` | {'str': 658} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3215 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
