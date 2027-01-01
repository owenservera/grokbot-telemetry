# sandbox_telemetry_parse — 2027-01-01 11:02:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6095452 lines=8705
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3932 |
| `process_role_sample` | 3932 |
| `store_fuse_start` | 829 |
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
| `chromeBrowserPssKb` | {'int': 3932} |
| `chromeGpuPssKb` | {'int': 3932} |
| `chromeOtherPssKb` | {'int': 3932} |
| `chromeProcesses` | {'int': 3932} |
| `chromeProfiles` | {'int': 3932} |
| `chromeRendererMaxPssKb` | {'int': 3932} |
| `chromeRendererPssKb` | {'int': 3932} |
| `chromeRenderers` | {'int': 3932} |
| `chromeTabs` | {'int': 3932} |
| `chromeTabsProbedProfiles` | {'int': 3932} |
| `chromeUtilityPssKb` | {'int': 3932} |
| `desktopPssKb` | {'int': 3932} |
| `hostPssKb` | {'int': 3932} |
| `initMode` | {'str': 3932} |
| `kind` | {'str': 3932} |
| `memAvailableKb` | {'int': 3932} |
| `memTotalKb` | {'int': 3932} |
| `memoryTuning` | {'bool': 3932} |
| `otherPssKb` | {'int': 3932} |
| `processes` | {'int': 3932} |
| `pssFallbackProcesses` | {'int': 3932} |
| `pssShmemKb` | {'int': 3932} |
| `shmemKb` | {'int': 3932} |
| `systemdProcesses` | {'int': 3932} |
| `systemdPssKb` | {'int': 3932} |
| `tmpfsDevShmKb` | {'int': 3932} |
| `tmpfsOtherKb` | {'int': 3932} |
| `tmpfsRunKb` | {'int': 3932} |
| `tmpfsRunUserKb` | {'int': 3932} |
| `tmpfsTailnetKb` | {'int': 3932} |
| `tmpfsTotalUsedKb` | {'int': 3932} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3932} |
| `boundedLogPssKb` | {'int': 3932} |
| `boxNodeOtherPssKb` | {'int': 3932} |
| `boxSystemPssKb` | {'int': 3932} |
| `cookiePersistPssKb` | {'int': 3932} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3932} |
| `desktopOtherPssKb` | {'int': 3932} |
| `egressTunnelPssKb` | {'int': 3932} |
| `execDaemonPrimaryPssKb` | {'int': 3932} |
| `execDaemonWindowProcesses` | {'int': 3932} |
| `execDaemonWindowPssKb` | {'int': 3932} |
| `exitWatchPssKb` | {'int': 3932} |
| `kind` | {'str': 3932} |
| `memoryTuning` | {'bool': 3932} |
| `memoryWatchPssKb` | {'int': 3932} |
| `picomPssKb` | {'int': 3932} |
| `playwrightServerPssKb` | {'int': 3932} |
| `playwrightWorkerPssKb` | {'int': 3932} |
| `sandHostPssKb` | {'int': 3932} |
| `sessionSyncPssKb` | {'int': 3932} |
| `storeFusePssKb` | {'int': 3932} |
| `supervisorPssKb` | {'int': 3932} |
| `systemdJournaldPssKb` | {'int': 3932} |
| `systemdOtherPssKb` | {'int': 3932} |
| `trustAnchorsPssKb` | {'int': 3932} |
| `uaGovernorPssKb` | {'int': 3932} |
| `unrecognizedNodeProcesses` | {'int': 3932} |
| `unrecognizedNodePssKb` | {'int': 3932} |
| `unrecognizedOtherPssKb` | {'int': 3932} |
| `webBotAuthPssKb` | {'int': 3932} |
| `websockifyPssKb` | {'int': 3932} |
| `windowRouterPssKb` | {'int': 3932} |
| `x11vncPssKb` | {'int': 3932} |
| `xfcePanelPssKb` | {'int': 3932} |
| `xfwm4PssKb` | {'int': 3932} |
| `xvfbPssKb` | {'int': 3932} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 829} |
| `kind` | {'str': 829} |
| `source` | {'str': 829} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3932 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
