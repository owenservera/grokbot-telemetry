# sandbox_telemetry_parse — 2026-12-30 08:43:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2848589 lines=4041
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1839 |
| `process_role_sample` | 1839 |
| `store_fuse_start` | 355 |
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
| `chromeBrowserPssKb` | {'int': 1839} |
| `chromeGpuPssKb` | {'int': 1839} |
| `chromeOtherPssKb` | {'int': 1839} |
| `chromeProcesses` | {'int': 1839} |
| `chromeProfiles` | {'int': 1839} |
| `chromeRendererMaxPssKb` | {'int': 1839} |
| `chromeRendererPssKb` | {'int': 1839} |
| `chromeRenderers` | {'int': 1839} |
| `chromeTabs` | {'int': 1839} |
| `chromeTabsProbedProfiles` | {'int': 1839} |
| `chromeUtilityPssKb` | {'int': 1839} |
| `desktopPssKb` | {'int': 1839} |
| `hostPssKb` | {'int': 1839} |
| `initMode` | {'str': 1839} |
| `kind` | {'str': 1839} |
| `memAvailableKb` | {'int': 1839} |
| `memTotalKb` | {'int': 1839} |
| `memoryTuning` | {'bool': 1839} |
| `otherPssKb` | {'int': 1839} |
| `processes` | {'int': 1839} |
| `pssFallbackProcesses` | {'int': 1839} |
| `pssShmemKb` | {'int': 1839} |
| `shmemKb` | {'int': 1839} |
| `systemdProcesses` | {'int': 1839} |
| `systemdPssKb` | {'int': 1839} |
| `tmpfsDevShmKb` | {'int': 1839} |
| `tmpfsOtherKb` | {'int': 1839} |
| `tmpfsRunKb` | {'int': 1839} |
| `tmpfsRunUserKb` | {'int': 1839} |
| `tmpfsTailnetKb` | {'int': 1839} |
| `tmpfsTotalUsedKb` | {'int': 1839} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1839} |
| `boundedLogPssKb` | {'int': 1839} |
| `boxNodeOtherPssKb` | {'int': 1839} |
| `boxSystemPssKb` | {'int': 1839} |
| `cookiePersistPssKb` | {'int': 1839} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1839} |
| `desktopOtherPssKb` | {'int': 1839} |
| `egressTunnelPssKb` | {'int': 1839} |
| `execDaemonPrimaryPssKb` | {'int': 1839} |
| `execDaemonWindowProcesses` | {'int': 1839} |
| `execDaemonWindowPssKb` | {'int': 1839} |
| `exitWatchPssKb` | {'int': 1839} |
| `kind` | {'str': 1839} |
| `memoryTuning` | {'bool': 1839} |
| `memoryWatchPssKb` | {'int': 1839} |
| `picomPssKb` | {'int': 1839} |
| `playwrightServerPssKb` | {'int': 1839} |
| `playwrightWorkerPssKb` | {'int': 1839} |
| `sandHostPssKb` | {'int': 1839} |
| `sessionSyncPssKb` | {'int': 1839} |
| `storeFusePssKb` | {'int': 1839} |
| `supervisorPssKb` | {'int': 1839} |
| `systemdJournaldPssKb` | {'int': 1839} |
| `systemdOtherPssKb` | {'int': 1839} |
| `trustAnchorsPssKb` | {'int': 1839} |
| `uaGovernorPssKb` | {'int': 1839} |
| `unrecognizedNodeProcesses` | {'int': 1839} |
| `unrecognizedNodePssKb` | {'int': 1839} |
| `unrecognizedOtherPssKb` | {'int': 1839} |
| `webBotAuthPssKb` | {'int': 1839} |
| `websockifyPssKb` | {'int': 1839} |
| `windowRouterPssKb` | {'int': 1839} |
| `x11vncPssKb` | {'int': 1839} |
| `xfcePanelPssKb` | {'int': 1839} |
| `xfwm4PssKb` | {'int': 1839} |
| `xvfbPssKb` | {'int': 1839} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 355} |
| `kind` | {'str': 355} |
| `source` | {'str': 355} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1839 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
