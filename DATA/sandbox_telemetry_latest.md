# sandbox_telemetry_parse — 2027-01-01 21:35:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6767147 lines=9670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4365 |
| `process_role_sample` | 4365 |
| `store_fuse_start` | 928 |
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
| `chromeBrowserPssKb` | {'int': 4365} |
| `chromeGpuPssKb` | {'int': 4365} |
| `chromeOtherPssKb` | {'int': 4365} |
| `chromeProcesses` | {'int': 4365} |
| `chromeProfiles` | {'int': 4365} |
| `chromeRendererMaxPssKb` | {'int': 4365} |
| `chromeRendererPssKb` | {'int': 4365} |
| `chromeRenderers` | {'int': 4365} |
| `chromeTabs` | {'int': 4365} |
| `chromeTabsProbedProfiles` | {'int': 4365} |
| `chromeUtilityPssKb` | {'int': 4365} |
| `desktopPssKb` | {'int': 4365} |
| `hostPssKb` | {'int': 4365} |
| `initMode` | {'str': 4365} |
| `kind` | {'str': 4365} |
| `memAvailableKb` | {'int': 4365} |
| `memTotalKb` | {'int': 4365} |
| `memoryTuning` | {'bool': 4365} |
| `otherPssKb` | {'int': 4365} |
| `processes` | {'int': 4365} |
| `pssFallbackProcesses` | {'int': 4365} |
| `pssShmemKb` | {'int': 4365} |
| `shmemKb` | {'int': 4365} |
| `systemdProcesses` | {'int': 4365} |
| `systemdPssKb` | {'int': 4365} |
| `tmpfsDevShmKb` | {'int': 4365} |
| `tmpfsOtherKb` | {'int': 4365} |
| `tmpfsRunKb` | {'int': 4365} |
| `tmpfsRunUserKb` | {'int': 4365} |
| `tmpfsTailnetKb` | {'int': 4365} |
| `tmpfsTotalUsedKb` | {'int': 4365} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4365} |
| `boundedLogPssKb` | {'int': 4365} |
| `boxNodeOtherPssKb` | {'int': 4365} |
| `boxSystemPssKb` | {'int': 4365} |
| `cookiePersistPssKb` | {'int': 4365} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4365} |
| `desktopOtherPssKb` | {'int': 4365} |
| `egressTunnelPssKb` | {'int': 4365} |
| `execDaemonPrimaryPssKb` | {'int': 4365} |
| `execDaemonWindowProcesses` | {'int': 4365} |
| `execDaemonWindowPssKb` | {'int': 4365} |
| `exitWatchPssKb` | {'int': 4365} |
| `kind` | {'str': 4365} |
| `memoryTuning` | {'bool': 4365} |
| `memoryWatchPssKb` | {'int': 4365} |
| `picomPssKb` | {'int': 4365} |
| `playwrightServerPssKb` | {'int': 4365} |
| `playwrightWorkerPssKb` | {'int': 4365} |
| `sandHostPssKb` | {'int': 4365} |
| `sessionSyncPssKb` | {'int': 4365} |
| `storeFusePssKb` | {'int': 4365} |
| `supervisorPssKb` | {'int': 4365} |
| `systemdJournaldPssKb` | {'int': 4365} |
| `systemdOtherPssKb` | {'int': 4365} |
| `trustAnchorsPssKb` | {'int': 4365} |
| `uaGovernorPssKb` | {'int': 4365} |
| `unrecognizedNodeProcesses` | {'int': 4365} |
| `unrecognizedNodePssKb` | {'int': 4365} |
| `unrecognizedOtherPssKb` | {'int': 4365} |
| `webBotAuthPssKb` | {'int': 4365} |
| `websockifyPssKb` | {'int': 4365} |
| `windowRouterPssKb` | {'int': 4365} |
| `x11vncPssKb` | {'int': 4365} |
| `xfcePanelPssKb` | {'int': 4365} |
| `xfwm4PssKb` | {'int': 4365} |
| `xvfbPssKb` | {'int': 4365} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 928} |
| `kind` | {'str': 928} |
| `source` | {'str': 928} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4365 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
