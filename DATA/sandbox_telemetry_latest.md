# sandbox_telemetry_parse — 2026-12-29 07:05:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1139535 lines=1626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 735 |
| `process_role_sample` | 735 |
| `store_fuse_start` | 148 |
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
| `chromeBrowserPssKb` | {'int': 735} |
| `chromeGpuPssKb` | {'int': 735} |
| `chromeOtherPssKb` | {'int': 735} |
| `chromeProcesses` | {'int': 735} |
| `chromeProfiles` | {'int': 735} |
| `chromeRendererMaxPssKb` | {'int': 735} |
| `chromeRendererPssKb` | {'int': 735} |
| `chromeRenderers` | {'int': 735} |
| `chromeTabs` | {'int': 735} |
| `chromeTabsProbedProfiles` | {'int': 735} |
| `chromeUtilityPssKb` | {'int': 735} |
| `desktopPssKb` | {'int': 735} |
| `hostPssKb` | {'int': 735} |
| `initMode` | {'str': 735} |
| `kind` | {'str': 735} |
| `memAvailableKb` | {'int': 735} |
| `memTotalKb` | {'int': 735} |
| `memoryTuning` | {'bool': 735} |
| `otherPssKb` | {'int': 735} |
| `processes` | {'int': 735} |
| `pssFallbackProcesses` | {'int': 735} |
| `pssShmemKb` | {'int': 735} |
| `shmemKb` | {'int': 735} |
| `systemdProcesses` | {'int': 735} |
| `systemdPssKb` | {'int': 735} |
| `tmpfsDevShmKb` | {'int': 735} |
| `tmpfsOtherKb` | {'int': 735} |
| `tmpfsRunKb` | {'int': 735} |
| `tmpfsRunUserKb` | {'int': 735} |
| `tmpfsTailnetKb` | {'int': 735} |
| `tmpfsTotalUsedKb` | {'int': 735} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 735} |
| `boundedLogPssKb` | {'int': 735} |
| `boxNodeOtherPssKb` | {'int': 735} |
| `boxSystemPssKb` | {'int': 735} |
| `cookiePersistPssKb` | {'int': 735} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 735} |
| `desktopOtherPssKb` | {'int': 735} |
| `egressTunnelPssKb` | {'int': 735} |
| `execDaemonPrimaryPssKb` | {'int': 735} |
| `execDaemonWindowProcesses` | {'int': 735} |
| `execDaemonWindowPssKb` | {'int': 735} |
| `exitWatchPssKb` | {'int': 735} |
| `kind` | {'str': 735} |
| `memoryTuning` | {'bool': 735} |
| `memoryWatchPssKb` | {'int': 735} |
| `picomPssKb` | {'int': 735} |
| `playwrightServerPssKb` | {'int': 735} |
| `playwrightWorkerPssKb` | {'int': 735} |
| `sandHostPssKb` | {'int': 735} |
| `sessionSyncPssKb` | {'int': 735} |
| `storeFusePssKb` | {'int': 735} |
| `supervisorPssKb` | {'int': 735} |
| `systemdJournaldPssKb` | {'int': 735} |
| `systemdOtherPssKb` | {'int': 735} |
| `trustAnchorsPssKb` | {'int': 735} |
| `uaGovernorPssKb` | {'int': 735} |
| `unrecognizedNodeProcesses` | {'int': 735} |
| `unrecognizedNodePssKb` | {'int': 735} |
| `unrecognizedOtherPssKb` | {'int': 735} |
| `webBotAuthPssKb` | {'int': 735} |
| `websockifyPssKb` | {'int': 735} |
| `windowRouterPssKb` | {'int': 735} |
| `x11vncPssKb` | {'int': 735} |
| `xfcePanelPssKb` | {'int': 735} |
| `xfwm4PssKb` | {'int': 735} |
| `xvfbPssKb` | {'int': 735} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 148} |
| `kind` | {'str': 148} |
| `source` | {'str': 148} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=735 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
