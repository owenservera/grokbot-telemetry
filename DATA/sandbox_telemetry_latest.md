# sandbox_telemetry_parse — 2026-12-31 03:25:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4062952 lines=5781
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2622 |
| `process_role_sample` | 2622 |
| `store_fuse_start` | 525 |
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
| `chromeBrowserPssKb` | {'int': 2622} |
| `chromeGpuPssKb` | {'int': 2622} |
| `chromeOtherPssKb` | {'int': 2622} |
| `chromeProcesses` | {'int': 2622} |
| `chromeProfiles` | {'int': 2622} |
| `chromeRendererMaxPssKb` | {'int': 2622} |
| `chromeRendererPssKb` | {'int': 2622} |
| `chromeRenderers` | {'int': 2622} |
| `chromeTabs` | {'int': 2622} |
| `chromeTabsProbedProfiles` | {'int': 2622} |
| `chromeUtilityPssKb` | {'int': 2622} |
| `desktopPssKb` | {'int': 2622} |
| `hostPssKb` | {'int': 2622} |
| `initMode` | {'str': 2622} |
| `kind` | {'str': 2622} |
| `memAvailableKb` | {'int': 2622} |
| `memTotalKb` | {'int': 2622} |
| `memoryTuning` | {'bool': 2622} |
| `otherPssKb` | {'int': 2622} |
| `processes` | {'int': 2622} |
| `pssFallbackProcesses` | {'int': 2622} |
| `pssShmemKb` | {'int': 2622} |
| `shmemKb` | {'int': 2622} |
| `systemdProcesses` | {'int': 2622} |
| `systemdPssKb` | {'int': 2622} |
| `tmpfsDevShmKb` | {'int': 2622} |
| `tmpfsOtherKb` | {'int': 2622} |
| `tmpfsRunKb` | {'int': 2622} |
| `tmpfsRunUserKb` | {'int': 2622} |
| `tmpfsTailnetKb` | {'int': 2622} |
| `tmpfsTotalUsedKb` | {'int': 2622} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2622} |
| `boundedLogPssKb` | {'int': 2622} |
| `boxNodeOtherPssKb` | {'int': 2622} |
| `boxSystemPssKb` | {'int': 2622} |
| `cookiePersistPssKb` | {'int': 2622} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2622} |
| `desktopOtherPssKb` | {'int': 2622} |
| `egressTunnelPssKb` | {'int': 2622} |
| `execDaemonPrimaryPssKb` | {'int': 2622} |
| `execDaemonWindowProcesses` | {'int': 2622} |
| `execDaemonWindowPssKb` | {'int': 2622} |
| `exitWatchPssKb` | {'int': 2622} |
| `kind` | {'str': 2622} |
| `memoryTuning` | {'bool': 2622} |
| `memoryWatchPssKb` | {'int': 2622} |
| `picomPssKb` | {'int': 2622} |
| `playwrightServerPssKb` | {'int': 2622} |
| `playwrightWorkerPssKb` | {'int': 2622} |
| `sandHostPssKb` | {'int': 2622} |
| `sessionSyncPssKb` | {'int': 2622} |
| `storeFusePssKb` | {'int': 2622} |
| `supervisorPssKb` | {'int': 2622} |
| `systemdJournaldPssKb` | {'int': 2622} |
| `systemdOtherPssKb` | {'int': 2622} |
| `trustAnchorsPssKb` | {'int': 2622} |
| `uaGovernorPssKb` | {'int': 2622} |
| `unrecognizedNodeProcesses` | {'int': 2622} |
| `unrecognizedNodePssKb` | {'int': 2622} |
| `unrecognizedOtherPssKb` | {'int': 2622} |
| `webBotAuthPssKb` | {'int': 2622} |
| `websockifyPssKb` | {'int': 2622} |
| `windowRouterPssKb` | {'int': 2622} |
| `x11vncPssKb` | {'int': 2622} |
| `xfcePanelPssKb` | {'int': 2622} |
| `xfwm4PssKb` | {'int': 2622} |
| `xvfbPssKb` | {'int': 2622} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 525} |
| `kind` | {'str': 525} |
| `source` | {'str': 525} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2622 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
