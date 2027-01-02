# sandbox_telemetry_parse — 2027-01-02 03:29:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7148378 lines=10213
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4611 |
| `process_role_sample` | 4611 |
| `store_fuse_start` | 979 |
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
| `chromeBrowserPssKb` | {'int': 4611} |
| `chromeGpuPssKb` | {'int': 4611} |
| `chromeOtherPssKb` | {'int': 4611} |
| `chromeProcesses` | {'int': 4611} |
| `chromeProfiles` | {'int': 4611} |
| `chromeRendererMaxPssKb` | {'int': 4611} |
| `chromeRendererPssKb` | {'int': 4611} |
| `chromeRenderers` | {'int': 4611} |
| `chromeTabs` | {'int': 4611} |
| `chromeTabsProbedProfiles` | {'int': 4611} |
| `chromeUtilityPssKb` | {'int': 4611} |
| `desktopPssKb` | {'int': 4611} |
| `hostPssKb` | {'int': 4611} |
| `initMode` | {'str': 4611} |
| `kind` | {'str': 4611} |
| `memAvailableKb` | {'int': 4611} |
| `memTotalKb` | {'int': 4611} |
| `memoryTuning` | {'bool': 4611} |
| `otherPssKb` | {'int': 4611} |
| `processes` | {'int': 4611} |
| `pssFallbackProcesses` | {'int': 4611} |
| `pssShmemKb` | {'int': 4611} |
| `shmemKb` | {'int': 4611} |
| `systemdProcesses` | {'int': 4611} |
| `systemdPssKb` | {'int': 4611} |
| `tmpfsDevShmKb` | {'int': 4611} |
| `tmpfsOtherKb` | {'int': 4611} |
| `tmpfsRunKb` | {'int': 4611} |
| `tmpfsRunUserKb` | {'int': 4611} |
| `tmpfsTailnetKb` | {'int': 4611} |
| `tmpfsTotalUsedKb` | {'int': 4611} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4611} |
| `boundedLogPssKb` | {'int': 4611} |
| `boxNodeOtherPssKb` | {'int': 4611} |
| `boxSystemPssKb` | {'int': 4611} |
| `cookiePersistPssKb` | {'int': 4611} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4611} |
| `desktopOtherPssKb` | {'int': 4611} |
| `egressTunnelPssKb` | {'int': 4611} |
| `execDaemonPrimaryPssKb` | {'int': 4611} |
| `execDaemonWindowProcesses` | {'int': 4611} |
| `execDaemonWindowPssKb` | {'int': 4611} |
| `exitWatchPssKb` | {'int': 4611} |
| `kind` | {'str': 4611} |
| `memoryTuning` | {'bool': 4611} |
| `memoryWatchPssKb` | {'int': 4611} |
| `picomPssKb` | {'int': 4611} |
| `playwrightServerPssKb` | {'int': 4611} |
| `playwrightWorkerPssKb` | {'int': 4611} |
| `sandHostPssKb` | {'int': 4611} |
| `sessionSyncPssKb` | {'int': 4611} |
| `storeFusePssKb` | {'int': 4611} |
| `supervisorPssKb` | {'int': 4611} |
| `systemdJournaldPssKb` | {'int': 4611} |
| `systemdOtherPssKb` | {'int': 4611} |
| `trustAnchorsPssKb` | {'int': 4611} |
| `uaGovernorPssKb` | {'int': 4611} |
| `unrecognizedNodeProcesses` | {'int': 4611} |
| `unrecognizedNodePssKb` | {'int': 4611} |
| `unrecognizedOtherPssKb` | {'int': 4611} |
| `webBotAuthPssKb` | {'int': 4611} |
| `websockifyPssKb` | {'int': 4611} |
| `windowRouterPssKb` | {'int': 4611} |
| `x11vncPssKb` | {'int': 4611} |
| `xfcePanelPssKb` | {'int': 4611} |
| `xfwm4PssKb` | {'int': 4611} |
| `xvfbPssKb` | {'int': 4611} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 979} |
| `kind` | {'str': 979} |
| `source` | {'str': 979} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4611 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
