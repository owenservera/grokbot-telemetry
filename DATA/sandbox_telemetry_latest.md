# sandbox_telemetry_parse — 2027-01-02 03:26:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7145306 lines=10209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4609 |
| `process_role_sample` | 4609 |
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
| `chromeBrowserPssKb` | {'int': 4609} |
| `chromeGpuPssKb` | {'int': 4609} |
| `chromeOtherPssKb` | {'int': 4609} |
| `chromeProcesses` | {'int': 4609} |
| `chromeProfiles` | {'int': 4609} |
| `chromeRendererMaxPssKb` | {'int': 4609} |
| `chromeRendererPssKb` | {'int': 4609} |
| `chromeRenderers` | {'int': 4609} |
| `chromeTabs` | {'int': 4609} |
| `chromeTabsProbedProfiles` | {'int': 4609} |
| `chromeUtilityPssKb` | {'int': 4609} |
| `desktopPssKb` | {'int': 4609} |
| `hostPssKb` | {'int': 4609} |
| `initMode` | {'str': 4609} |
| `kind` | {'str': 4609} |
| `memAvailableKb` | {'int': 4609} |
| `memTotalKb` | {'int': 4609} |
| `memoryTuning` | {'bool': 4609} |
| `otherPssKb` | {'int': 4609} |
| `processes` | {'int': 4609} |
| `pssFallbackProcesses` | {'int': 4609} |
| `pssShmemKb` | {'int': 4609} |
| `shmemKb` | {'int': 4609} |
| `systemdProcesses` | {'int': 4609} |
| `systemdPssKb` | {'int': 4609} |
| `tmpfsDevShmKb` | {'int': 4609} |
| `tmpfsOtherKb` | {'int': 4609} |
| `tmpfsRunKb` | {'int': 4609} |
| `tmpfsRunUserKb` | {'int': 4609} |
| `tmpfsTailnetKb` | {'int': 4609} |
| `tmpfsTotalUsedKb` | {'int': 4609} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4609} |
| `boundedLogPssKb` | {'int': 4609} |
| `boxNodeOtherPssKb` | {'int': 4609} |
| `boxSystemPssKb` | {'int': 4609} |
| `cookiePersistPssKb` | {'int': 4609} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4609} |
| `desktopOtherPssKb` | {'int': 4609} |
| `egressTunnelPssKb` | {'int': 4609} |
| `execDaemonPrimaryPssKb` | {'int': 4609} |
| `execDaemonWindowProcesses` | {'int': 4609} |
| `execDaemonWindowPssKb` | {'int': 4609} |
| `exitWatchPssKb` | {'int': 4609} |
| `kind` | {'str': 4609} |
| `memoryTuning` | {'bool': 4609} |
| `memoryWatchPssKb` | {'int': 4609} |
| `picomPssKb` | {'int': 4609} |
| `playwrightServerPssKb` | {'int': 4609} |
| `playwrightWorkerPssKb` | {'int': 4609} |
| `sandHostPssKb` | {'int': 4609} |
| `sessionSyncPssKb` | {'int': 4609} |
| `storeFusePssKb` | {'int': 4609} |
| `supervisorPssKb` | {'int': 4609} |
| `systemdJournaldPssKb` | {'int': 4609} |
| `systemdOtherPssKb` | {'int': 4609} |
| `trustAnchorsPssKb` | {'int': 4609} |
| `uaGovernorPssKb` | {'int': 4609} |
| `unrecognizedNodeProcesses` | {'int': 4609} |
| `unrecognizedNodePssKb` | {'int': 4609} |
| `unrecognizedOtherPssKb` | {'int': 4609} |
| `webBotAuthPssKb` | {'int': 4609} |
| `websockifyPssKb` | {'int': 4609} |
| `windowRouterPssKb` | {'int': 4609} |
| `x11vncPssKb` | {'int': 4609} |
| `xfcePanelPssKb` | {'int': 4609} |
| `xfwm4PssKb` | {'int': 4609} |
| `xvfbPssKb` | {'int': 4609} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 979} |
| `kind` | {'str': 979} |
| `source` | {'str': 979} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4609 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
