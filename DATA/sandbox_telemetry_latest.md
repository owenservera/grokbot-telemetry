# sandbox_telemetry_parse — 2026-12-30 14:54:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3254660 lines=4619
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2101 |
| `process_role_sample` | 2101 |
| `store_fuse_start` | 409 |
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
| `chromeBrowserPssKb` | {'int': 2101} |
| `chromeGpuPssKb` | {'int': 2101} |
| `chromeOtherPssKb` | {'int': 2101} |
| `chromeProcesses` | {'int': 2101} |
| `chromeProfiles` | {'int': 2101} |
| `chromeRendererMaxPssKb` | {'int': 2101} |
| `chromeRendererPssKb` | {'int': 2101} |
| `chromeRenderers` | {'int': 2101} |
| `chromeTabs` | {'int': 2101} |
| `chromeTabsProbedProfiles` | {'int': 2101} |
| `chromeUtilityPssKb` | {'int': 2101} |
| `desktopPssKb` | {'int': 2101} |
| `hostPssKb` | {'int': 2101} |
| `initMode` | {'str': 2101} |
| `kind` | {'str': 2101} |
| `memAvailableKb` | {'int': 2101} |
| `memTotalKb` | {'int': 2101} |
| `memoryTuning` | {'bool': 2101} |
| `otherPssKb` | {'int': 2101} |
| `processes` | {'int': 2101} |
| `pssFallbackProcesses` | {'int': 2101} |
| `pssShmemKb` | {'int': 2101} |
| `shmemKb` | {'int': 2101} |
| `systemdProcesses` | {'int': 2101} |
| `systemdPssKb` | {'int': 2101} |
| `tmpfsDevShmKb` | {'int': 2101} |
| `tmpfsOtherKb` | {'int': 2101} |
| `tmpfsRunKb` | {'int': 2101} |
| `tmpfsRunUserKb` | {'int': 2101} |
| `tmpfsTailnetKb` | {'int': 2101} |
| `tmpfsTotalUsedKb` | {'int': 2101} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2101} |
| `boundedLogPssKb` | {'int': 2101} |
| `boxNodeOtherPssKb` | {'int': 2101} |
| `boxSystemPssKb` | {'int': 2101} |
| `cookiePersistPssKb` | {'int': 2101} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2101} |
| `desktopOtherPssKb` | {'int': 2101} |
| `egressTunnelPssKb` | {'int': 2101} |
| `execDaemonPrimaryPssKb` | {'int': 2101} |
| `execDaemonWindowProcesses` | {'int': 2101} |
| `execDaemonWindowPssKb` | {'int': 2101} |
| `exitWatchPssKb` | {'int': 2101} |
| `kind` | {'str': 2101} |
| `memoryTuning` | {'bool': 2101} |
| `memoryWatchPssKb` | {'int': 2101} |
| `picomPssKb` | {'int': 2101} |
| `playwrightServerPssKb` | {'int': 2101} |
| `playwrightWorkerPssKb` | {'int': 2101} |
| `sandHostPssKb` | {'int': 2101} |
| `sessionSyncPssKb` | {'int': 2101} |
| `storeFusePssKb` | {'int': 2101} |
| `supervisorPssKb` | {'int': 2101} |
| `systemdJournaldPssKb` | {'int': 2101} |
| `systemdOtherPssKb` | {'int': 2101} |
| `trustAnchorsPssKb` | {'int': 2101} |
| `uaGovernorPssKb` | {'int': 2101} |
| `unrecognizedNodeProcesses` | {'int': 2101} |
| `unrecognizedNodePssKb` | {'int': 2101} |
| `unrecognizedOtherPssKb` | {'int': 2101} |
| `webBotAuthPssKb` | {'int': 2101} |
| `websockifyPssKb` | {'int': 2101} |
| `windowRouterPssKb` | {'int': 2101} |
| `x11vncPssKb` | {'int': 2101} |
| `xfcePanelPssKb` | {'int': 2101} |
| `xfwm4PssKb` | {'int': 2101} |
| `xvfbPssKb` | {'int': 2101} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 409} |
| `kind` | {'str': 409} |
| `source` | {'str': 409} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2101 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
