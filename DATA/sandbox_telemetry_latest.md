# sandbox_telemetry_parse — 2027-01-02 07:15:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7393473 lines=10564
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4769 |
| `process_role_sample` | 4769 |
| `store_fuse_start` | 1014 |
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
| `chromeBrowserPssKb` | {'int': 4769} |
| `chromeGpuPssKb` | {'int': 4769} |
| `chromeOtherPssKb` | {'int': 4769} |
| `chromeProcesses` | {'int': 4769} |
| `chromeProfiles` | {'int': 4769} |
| `chromeRendererMaxPssKb` | {'int': 4769} |
| `chromeRendererPssKb` | {'int': 4769} |
| `chromeRenderers` | {'int': 4769} |
| `chromeTabs` | {'int': 4769} |
| `chromeTabsProbedProfiles` | {'int': 4769} |
| `chromeUtilityPssKb` | {'int': 4769} |
| `desktopPssKb` | {'int': 4769} |
| `hostPssKb` | {'int': 4769} |
| `initMode` | {'str': 4769} |
| `kind` | {'str': 4769} |
| `memAvailableKb` | {'int': 4769} |
| `memTotalKb` | {'int': 4769} |
| `memoryTuning` | {'bool': 4769} |
| `otherPssKb` | {'int': 4769} |
| `processes` | {'int': 4769} |
| `pssFallbackProcesses` | {'int': 4769} |
| `pssShmemKb` | {'int': 4769} |
| `shmemKb` | {'int': 4769} |
| `systemdProcesses` | {'int': 4769} |
| `systemdPssKb` | {'int': 4769} |
| `tmpfsDevShmKb` | {'int': 4769} |
| `tmpfsOtherKb` | {'int': 4769} |
| `tmpfsRunKb` | {'int': 4769} |
| `tmpfsRunUserKb` | {'int': 4769} |
| `tmpfsTailnetKb` | {'int': 4769} |
| `tmpfsTotalUsedKb` | {'int': 4769} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4769} |
| `boundedLogPssKb` | {'int': 4769} |
| `boxNodeOtherPssKb` | {'int': 4769} |
| `boxSystemPssKb` | {'int': 4769} |
| `cookiePersistPssKb` | {'int': 4769} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4769} |
| `desktopOtherPssKb` | {'int': 4769} |
| `egressTunnelPssKb` | {'int': 4769} |
| `execDaemonPrimaryPssKb` | {'int': 4769} |
| `execDaemonWindowProcesses` | {'int': 4769} |
| `execDaemonWindowPssKb` | {'int': 4769} |
| `exitWatchPssKb` | {'int': 4769} |
| `kind` | {'str': 4769} |
| `memoryTuning` | {'bool': 4769} |
| `memoryWatchPssKb` | {'int': 4769} |
| `picomPssKb` | {'int': 4769} |
| `playwrightServerPssKb` | {'int': 4769} |
| `playwrightWorkerPssKb` | {'int': 4769} |
| `sandHostPssKb` | {'int': 4769} |
| `sessionSyncPssKb` | {'int': 4769} |
| `storeFusePssKb` | {'int': 4769} |
| `supervisorPssKb` | {'int': 4769} |
| `systemdJournaldPssKb` | {'int': 4769} |
| `systemdOtherPssKb` | {'int': 4769} |
| `trustAnchorsPssKb` | {'int': 4769} |
| `uaGovernorPssKb` | {'int': 4769} |
| `unrecognizedNodeProcesses` | {'int': 4769} |
| `unrecognizedNodePssKb` | {'int': 4769} |
| `unrecognizedOtherPssKb` | {'int': 4769} |
| `webBotAuthPssKb` | {'int': 4769} |
| `websockifyPssKb` | {'int': 4769} |
| `windowRouterPssKb` | {'int': 4769} |
| `x11vncPssKb` | {'int': 4769} |
| `xfcePanelPssKb` | {'int': 4769} |
| `xfwm4PssKb` | {'int': 4769} |
| `xvfbPssKb` | {'int': 4769} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1014} |
| `kind` | {'str': 1014} |
| `source` | {'str': 1014} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4769 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
