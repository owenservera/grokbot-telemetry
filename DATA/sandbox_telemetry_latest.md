# sandbox_telemetry_parse — 2026-12-31 18:10:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5013925 lines=7147
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3235 |
| `process_role_sample` | 3235 |
| `store_fuse_start` | 665 |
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
| `chromeBrowserPssKb` | {'int': 3235} |
| `chromeGpuPssKb` | {'int': 3235} |
| `chromeOtherPssKb` | {'int': 3235} |
| `chromeProcesses` | {'int': 3235} |
| `chromeProfiles` | {'int': 3235} |
| `chromeRendererMaxPssKb` | {'int': 3235} |
| `chromeRendererPssKb` | {'int': 3235} |
| `chromeRenderers` | {'int': 3235} |
| `chromeTabs` | {'int': 3235} |
| `chromeTabsProbedProfiles` | {'int': 3235} |
| `chromeUtilityPssKb` | {'int': 3235} |
| `desktopPssKb` | {'int': 3235} |
| `hostPssKb` | {'int': 3235} |
| `initMode` | {'str': 3235} |
| `kind` | {'str': 3235} |
| `memAvailableKb` | {'int': 3235} |
| `memTotalKb` | {'int': 3235} |
| `memoryTuning` | {'bool': 3235} |
| `otherPssKb` | {'int': 3235} |
| `processes` | {'int': 3235} |
| `pssFallbackProcesses` | {'int': 3235} |
| `pssShmemKb` | {'int': 3235} |
| `shmemKb` | {'int': 3235} |
| `systemdProcesses` | {'int': 3235} |
| `systemdPssKb` | {'int': 3235} |
| `tmpfsDevShmKb` | {'int': 3235} |
| `tmpfsOtherKb` | {'int': 3235} |
| `tmpfsRunKb` | {'int': 3235} |
| `tmpfsRunUserKb` | {'int': 3235} |
| `tmpfsTailnetKb` | {'int': 3235} |
| `tmpfsTotalUsedKb` | {'int': 3235} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3235} |
| `boundedLogPssKb` | {'int': 3235} |
| `boxNodeOtherPssKb` | {'int': 3235} |
| `boxSystemPssKb` | {'int': 3235} |
| `cookiePersistPssKb` | {'int': 3235} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3235} |
| `desktopOtherPssKb` | {'int': 3235} |
| `egressTunnelPssKb` | {'int': 3235} |
| `execDaemonPrimaryPssKb` | {'int': 3235} |
| `execDaemonWindowProcesses` | {'int': 3235} |
| `execDaemonWindowPssKb` | {'int': 3235} |
| `exitWatchPssKb` | {'int': 3235} |
| `kind` | {'str': 3235} |
| `memoryTuning` | {'bool': 3235} |
| `memoryWatchPssKb` | {'int': 3235} |
| `picomPssKb` | {'int': 3235} |
| `playwrightServerPssKb` | {'int': 3235} |
| `playwrightWorkerPssKb` | {'int': 3235} |
| `sandHostPssKb` | {'int': 3235} |
| `sessionSyncPssKb` | {'int': 3235} |
| `storeFusePssKb` | {'int': 3235} |
| `supervisorPssKb` | {'int': 3235} |
| `systemdJournaldPssKb` | {'int': 3235} |
| `systemdOtherPssKb` | {'int': 3235} |
| `trustAnchorsPssKb` | {'int': 3235} |
| `uaGovernorPssKb` | {'int': 3235} |
| `unrecognizedNodeProcesses` | {'int': 3235} |
| `unrecognizedNodePssKb` | {'int': 3235} |
| `unrecognizedOtherPssKb` | {'int': 3235} |
| `webBotAuthPssKb` | {'int': 3235} |
| `websockifyPssKb` | {'int': 3235} |
| `windowRouterPssKb` | {'int': 3235} |
| `x11vncPssKb` | {'int': 3235} |
| `xfcePanelPssKb` | {'int': 3235} |
| `xfwm4PssKb` | {'int': 3235} |
| `xvfbPssKb` | {'int': 3235} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 665} |
| `kind` | {'str': 665} |
| `source` | {'str': 665} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3235 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
