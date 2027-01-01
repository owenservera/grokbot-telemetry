# sandbox_telemetry_parse — 2027-01-01 15:43:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6384147 lines=9122
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4118 |
| `process_role_sample` | 4118 |
| `store_fuse_start` | 874 |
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
| `chromeBrowserPssKb` | {'int': 4118} |
| `chromeGpuPssKb` | {'int': 4118} |
| `chromeOtherPssKb` | {'int': 4118} |
| `chromeProcesses` | {'int': 4118} |
| `chromeProfiles` | {'int': 4118} |
| `chromeRendererMaxPssKb` | {'int': 4118} |
| `chromeRendererPssKb` | {'int': 4118} |
| `chromeRenderers` | {'int': 4118} |
| `chromeTabs` | {'int': 4118} |
| `chromeTabsProbedProfiles` | {'int': 4118} |
| `chromeUtilityPssKb` | {'int': 4118} |
| `desktopPssKb` | {'int': 4118} |
| `hostPssKb` | {'int': 4118} |
| `initMode` | {'str': 4118} |
| `kind` | {'str': 4118} |
| `memAvailableKb` | {'int': 4118} |
| `memTotalKb` | {'int': 4118} |
| `memoryTuning` | {'bool': 4118} |
| `otherPssKb` | {'int': 4118} |
| `processes` | {'int': 4118} |
| `pssFallbackProcesses` | {'int': 4118} |
| `pssShmemKb` | {'int': 4118} |
| `shmemKb` | {'int': 4118} |
| `systemdProcesses` | {'int': 4118} |
| `systemdPssKb` | {'int': 4118} |
| `tmpfsDevShmKb` | {'int': 4118} |
| `tmpfsOtherKb` | {'int': 4118} |
| `tmpfsRunKb` | {'int': 4118} |
| `tmpfsRunUserKb` | {'int': 4118} |
| `tmpfsTailnetKb` | {'int': 4118} |
| `tmpfsTotalUsedKb` | {'int': 4118} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4118} |
| `boundedLogPssKb` | {'int': 4118} |
| `boxNodeOtherPssKb` | {'int': 4118} |
| `boxSystemPssKb` | {'int': 4118} |
| `cookiePersistPssKb` | {'int': 4118} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4118} |
| `desktopOtherPssKb` | {'int': 4118} |
| `egressTunnelPssKb` | {'int': 4118} |
| `execDaemonPrimaryPssKb` | {'int': 4118} |
| `execDaemonWindowProcesses` | {'int': 4118} |
| `execDaemonWindowPssKb` | {'int': 4118} |
| `exitWatchPssKb` | {'int': 4118} |
| `kind` | {'str': 4118} |
| `memoryTuning` | {'bool': 4118} |
| `memoryWatchPssKb` | {'int': 4118} |
| `picomPssKb` | {'int': 4118} |
| `playwrightServerPssKb` | {'int': 4118} |
| `playwrightWorkerPssKb` | {'int': 4118} |
| `sandHostPssKb` | {'int': 4118} |
| `sessionSyncPssKb` | {'int': 4118} |
| `storeFusePssKb` | {'int': 4118} |
| `supervisorPssKb` | {'int': 4118} |
| `systemdJournaldPssKb` | {'int': 4118} |
| `systemdOtherPssKb` | {'int': 4118} |
| `trustAnchorsPssKb` | {'int': 4118} |
| `uaGovernorPssKb` | {'int': 4118} |
| `unrecognizedNodeProcesses` | {'int': 4118} |
| `unrecognizedNodePssKb` | {'int': 4118} |
| `unrecognizedOtherPssKb` | {'int': 4118} |
| `webBotAuthPssKb` | {'int': 4118} |
| `websockifyPssKb` | {'int': 4118} |
| `windowRouterPssKb` | {'int': 4118} |
| `x11vncPssKb` | {'int': 4118} |
| `xfcePanelPssKb` | {'int': 4118} |
| `xfwm4PssKb` | {'int': 4118} |
| `xvfbPssKb` | {'int': 4118} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4118 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
