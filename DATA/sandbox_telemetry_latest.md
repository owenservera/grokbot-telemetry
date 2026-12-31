# sandbox_telemetry_parse — 2026-12-31 01:06:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3916990 lines=5569
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2528 |
| `process_role_sample` | 2528 |
| `store_fuse_start` | 501 |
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
| `chromeBrowserPssKb` | {'int': 2528} |
| `chromeGpuPssKb` | {'int': 2528} |
| `chromeOtherPssKb` | {'int': 2528} |
| `chromeProcesses` | {'int': 2528} |
| `chromeProfiles` | {'int': 2528} |
| `chromeRendererMaxPssKb` | {'int': 2528} |
| `chromeRendererPssKb` | {'int': 2528} |
| `chromeRenderers` | {'int': 2528} |
| `chromeTabs` | {'int': 2528} |
| `chromeTabsProbedProfiles` | {'int': 2528} |
| `chromeUtilityPssKb` | {'int': 2528} |
| `desktopPssKb` | {'int': 2528} |
| `hostPssKb` | {'int': 2528} |
| `initMode` | {'str': 2528} |
| `kind` | {'str': 2528} |
| `memAvailableKb` | {'int': 2528} |
| `memTotalKb` | {'int': 2528} |
| `memoryTuning` | {'bool': 2528} |
| `otherPssKb` | {'int': 2528} |
| `processes` | {'int': 2528} |
| `pssFallbackProcesses` | {'int': 2528} |
| `pssShmemKb` | {'int': 2528} |
| `shmemKb` | {'int': 2528} |
| `systemdProcesses` | {'int': 2528} |
| `systemdPssKb` | {'int': 2528} |
| `tmpfsDevShmKb` | {'int': 2528} |
| `tmpfsOtherKb` | {'int': 2528} |
| `tmpfsRunKb` | {'int': 2528} |
| `tmpfsRunUserKb` | {'int': 2528} |
| `tmpfsTailnetKb` | {'int': 2528} |
| `tmpfsTotalUsedKb` | {'int': 2528} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2528} |
| `boundedLogPssKb` | {'int': 2528} |
| `boxNodeOtherPssKb` | {'int': 2528} |
| `boxSystemPssKb` | {'int': 2528} |
| `cookiePersistPssKb` | {'int': 2528} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2528} |
| `desktopOtherPssKb` | {'int': 2528} |
| `egressTunnelPssKb` | {'int': 2528} |
| `execDaemonPrimaryPssKb` | {'int': 2528} |
| `execDaemonWindowProcesses` | {'int': 2528} |
| `execDaemonWindowPssKb` | {'int': 2528} |
| `exitWatchPssKb` | {'int': 2528} |
| `kind` | {'str': 2528} |
| `memoryTuning` | {'bool': 2528} |
| `memoryWatchPssKb` | {'int': 2528} |
| `picomPssKb` | {'int': 2528} |
| `playwrightServerPssKb` | {'int': 2528} |
| `playwrightWorkerPssKb` | {'int': 2528} |
| `sandHostPssKb` | {'int': 2528} |
| `sessionSyncPssKb` | {'int': 2528} |
| `storeFusePssKb` | {'int': 2528} |
| `supervisorPssKb` | {'int': 2528} |
| `systemdJournaldPssKb` | {'int': 2528} |
| `systemdOtherPssKb` | {'int': 2528} |
| `trustAnchorsPssKb` | {'int': 2528} |
| `uaGovernorPssKb` | {'int': 2528} |
| `unrecognizedNodeProcesses` | {'int': 2528} |
| `unrecognizedNodePssKb` | {'int': 2528} |
| `unrecognizedOtherPssKb` | {'int': 2528} |
| `webBotAuthPssKb` | {'int': 2528} |
| `websockifyPssKb` | {'int': 2528} |
| `windowRouterPssKb` | {'int': 2528} |
| `x11vncPssKb` | {'int': 2528} |
| `xfcePanelPssKb` | {'int': 2528} |
| `xfwm4PssKb` | {'int': 2528} |
| `xvfbPssKb` | {'int': 2528} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 501} |
| `kind` | {'str': 501} |
| `source` | {'str': 501} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2528 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
