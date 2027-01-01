# sandbox_telemetry_parse — 2027-01-01 15:33:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6368797 lines=9102
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4108 |
| `process_role_sample` | 4108 |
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
| `chromeBrowserPssKb` | {'int': 4108} |
| `chromeGpuPssKb` | {'int': 4108} |
| `chromeOtherPssKb` | {'int': 4108} |
| `chromeProcesses` | {'int': 4108} |
| `chromeProfiles` | {'int': 4108} |
| `chromeRendererMaxPssKb` | {'int': 4108} |
| `chromeRendererPssKb` | {'int': 4108} |
| `chromeRenderers` | {'int': 4108} |
| `chromeTabs` | {'int': 4108} |
| `chromeTabsProbedProfiles` | {'int': 4108} |
| `chromeUtilityPssKb` | {'int': 4108} |
| `desktopPssKb` | {'int': 4108} |
| `hostPssKb` | {'int': 4108} |
| `initMode` | {'str': 4108} |
| `kind` | {'str': 4108} |
| `memAvailableKb` | {'int': 4108} |
| `memTotalKb` | {'int': 4108} |
| `memoryTuning` | {'bool': 4108} |
| `otherPssKb` | {'int': 4108} |
| `processes` | {'int': 4108} |
| `pssFallbackProcesses` | {'int': 4108} |
| `pssShmemKb` | {'int': 4108} |
| `shmemKb` | {'int': 4108} |
| `systemdProcesses` | {'int': 4108} |
| `systemdPssKb` | {'int': 4108} |
| `tmpfsDevShmKb` | {'int': 4108} |
| `tmpfsOtherKb` | {'int': 4108} |
| `tmpfsRunKb` | {'int': 4108} |
| `tmpfsRunUserKb` | {'int': 4108} |
| `tmpfsTailnetKb` | {'int': 4108} |
| `tmpfsTotalUsedKb` | {'int': 4108} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4108} |
| `boundedLogPssKb` | {'int': 4108} |
| `boxNodeOtherPssKb` | {'int': 4108} |
| `boxSystemPssKb` | {'int': 4108} |
| `cookiePersistPssKb` | {'int': 4108} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4108} |
| `desktopOtherPssKb` | {'int': 4108} |
| `egressTunnelPssKb` | {'int': 4108} |
| `execDaemonPrimaryPssKb` | {'int': 4108} |
| `execDaemonWindowProcesses` | {'int': 4108} |
| `execDaemonWindowPssKb` | {'int': 4108} |
| `exitWatchPssKb` | {'int': 4108} |
| `kind` | {'str': 4108} |
| `memoryTuning` | {'bool': 4108} |
| `memoryWatchPssKb` | {'int': 4108} |
| `picomPssKb` | {'int': 4108} |
| `playwrightServerPssKb` | {'int': 4108} |
| `playwrightWorkerPssKb` | {'int': 4108} |
| `sandHostPssKb` | {'int': 4108} |
| `sessionSyncPssKb` | {'int': 4108} |
| `storeFusePssKb` | {'int': 4108} |
| `supervisorPssKb` | {'int': 4108} |
| `systemdJournaldPssKb` | {'int': 4108} |
| `systemdOtherPssKb` | {'int': 4108} |
| `trustAnchorsPssKb` | {'int': 4108} |
| `uaGovernorPssKb` | {'int': 4108} |
| `unrecognizedNodeProcesses` | {'int': 4108} |
| `unrecognizedNodePssKb` | {'int': 4108} |
| `unrecognizedOtherPssKb` | {'int': 4108} |
| `webBotAuthPssKb` | {'int': 4108} |
| `websockifyPssKb` | {'int': 4108} |
| `windowRouterPssKb` | {'int': 4108} |
| `x11vncPssKb` | {'int': 4108} |
| `xfcePanelPssKb` | {'int': 4108} |
| `xfwm4PssKb` | {'int': 4108} |
| `xvfbPssKb` | {'int': 4108} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4108 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
