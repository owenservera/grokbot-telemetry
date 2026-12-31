# sandbox_telemetry_parse — 2026-12-31 03:57:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4091003 lines=5823
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2640 |
| `process_role_sample` | 2640 |
| `store_fuse_start` | 531 |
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
| `chromeBrowserPssKb` | {'int': 2640} |
| `chromeGpuPssKb` | {'int': 2640} |
| `chromeOtherPssKb` | {'int': 2640} |
| `chromeProcesses` | {'int': 2640} |
| `chromeProfiles` | {'int': 2640} |
| `chromeRendererMaxPssKb` | {'int': 2640} |
| `chromeRendererPssKb` | {'int': 2640} |
| `chromeRenderers` | {'int': 2640} |
| `chromeTabs` | {'int': 2640} |
| `chromeTabsProbedProfiles` | {'int': 2640} |
| `chromeUtilityPssKb` | {'int': 2640} |
| `desktopPssKb` | {'int': 2640} |
| `hostPssKb` | {'int': 2640} |
| `initMode` | {'str': 2640} |
| `kind` | {'str': 2640} |
| `memAvailableKb` | {'int': 2640} |
| `memTotalKb` | {'int': 2640} |
| `memoryTuning` | {'bool': 2640} |
| `otherPssKb` | {'int': 2640} |
| `processes` | {'int': 2640} |
| `pssFallbackProcesses` | {'int': 2640} |
| `pssShmemKb` | {'int': 2640} |
| `shmemKb` | {'int': 2640} |
| `systemdProcesses` | {'int': 2640} |
| `systemdPssKb` | {'int': 2640} |
| `tmpfsDevShmKb` | {'int': 2640} |
| `tmpfsOtherKb` | {'int': 2640} |
| `tmpfsRunKb` | {'int': 2640} |
| `tmpfsRunUserKb` | {'int': 2640} |
| `tmpfsTailnetKb` | {'int': 2640} |
| `tmpfsTotalUsedKb` | {'int': 2640} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2640} |
| `boundedLogPssKb` | {'int': 2640} |
| `boxNodeOtherPssKb` | {'int': 2640} |
| `boxSystemPssKb` | {'int': 2640} |
| `cookiePersistPssKb` | {'int': 2640} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2640} |
| `desktopOtherPssKb` | {'int': 2640} |
| `egressTunnelPssKb` | {'int': 2640} |
| `execDaemonPrimaryPssKb` | {'int': 2640} |
| `execDaemonWindowProcesses` | {'int': 2640} |
| `execDaemonWindowPssKb` | {'int': 2640} |
| `exitWatchPssKb` | {'int': 2640} |
| `kind` | {'str': 2640} |
| `memoryTuning` | {'bool': 2640} |
| `memoryWatchPssKb` | {'int': 2640} |
| `picomPssKb` | {'int': 2640} |
| `playwrightServerPssKb` | {'int': 2640} |
| `playwrightWorkerPssKb` | {'int': 2640} |
| `sandHostPssKb` | {'int': 2640} |
| `sessionSyncPssKb` | {'int': 2640} |
| `storeFusePssKb` | {'int': 2640} |
| `supervisorPssKb` | {'int': 2640} |
| `systemdJournaldPssKb` | {'int': 2640} |
| `systemdOtherPssKb` | {'int': 2640} |
| `trustAnchorsPssKb` | {'int': 2640} |
| `uaGovernorPssKb` | {'int': 2640} |
| `unrecognizedNodeProcesses` | {'int': 2640} |
| `unrecognizedNodePssKb` | {'int': 2640} |
| `unrecognizedOtherPssKb` | {'int': 2640} |
| `webBotAuthPssKb` | {'int': 2640} |
| `websockifyPssKb` | {'int': 2640} |
| `windowRouterPssKb` | {'int': 2640} |
| `x11vncPssKb` | {'int': 2640} |
| `xfcePanelPssKb` | {'int': 2640} |
| `xfwm4PssKb` | {'int': 2640} |
| `xvfbPssKb` | {'int': 2640} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 531} |
| `kind` | {'str': 531} |
| `source` | {'str': 531} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2640 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
