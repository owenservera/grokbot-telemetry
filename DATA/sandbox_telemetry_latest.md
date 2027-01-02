# sandbox_telemetry_parse — 2027-01-02 12:30:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7745195 lines=11064
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4996 |
| `process_role_sample` | 4996 |
| `store_fuse_start` | 1060 |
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
| `chromeBrowserPssKb` | {'int': 4996} |
| `chromeGpuPssKb` | {'int': 4996} |
| `chromeOtherPssKb` | {'int': 4996} |
| `chromeProcesses` | {'int': 4996} |
| `chromeProfiles` | {'int': 4996} |
| `chromeRendererMaxPssKb` | {'int': 4996} |
| `chromeRendererPssKb` | {'int': 4996} |
| `chromeRenderers` | {'int': 4996} |
| `chromeTabs` | {'int': 4996} |
| `chromeTabsProbedProfiles` | {'int': 4996} |
| `chromeUtilityPssKb` | {'int': 4996} |
| `desktopPssKb` | {'int': 4996} |
| `hostPssKb` | {'int': 4996} |
| `initMode` | {'str': 4996} |
| `kind` | {'str': 4996} |
| `memAvailableKb` | {'int': 4996} |
| `memTotalKb` | {'int': 4996} |
| `memoryTuning` | {'bool': 4996} |
| `otherPssKb` | {'int': 4996} |
| `processes` | {'int': 4996} |
| `pssFallbackProcesses` | {'int': 4996} |
| `pssShmemKb` | {'int': 4996} |
| `shmemKb` | {'int': 4996} |
| `systemdProcesses` | {'int': 4996} |
| `systemdPssKb` | {'int': 4996} |
| `tmpfsDevShmKb` | {'int': 4996} |
| `tmpfsOtherKb` | {'int': 4996} |
| `tmpfsRunKb` | {'int': 4996} |
| `tmpfsRunUserKb` | {'int': 4996} |
| `tmpfsTailnetKb` | {'int': 4996} |
| `tmpfsTotalUsedKb` | {'int': 4996} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4996} |
| `boundedLogPssKb` | {'int': 4996} |
| `boxNodeOtherPssKb` | {'int': 4996} |
| `boxSystemPssKb` | {'int': 4996} |
| `cookiePersistPssKb` | {'int': 4996} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4996} |
| `desktopOtherPssKb` | {'int': 4996} |
| `egressTunnelPssKb` | {'int': 4996} |
| `execDaemonPrimaryPssKb` | {'int': 4996} |
| `execDaemonWindowProcesses` | {'int': 4996} |
| `execDaemonWindowPssKb` | {'int': 4996} |
| `exitWatchPssKb` | {'int': 4996} |
| `kind` | {'str': 4996} |
| `memoryTuning` | {'bool': 4996} |
| `memoryWatchPssKb` | {'int': 4996} |
| `picomPssKb` | {'int': 4996} |
| `playwrightServerPssKb` | {'int': 4996} |
| `playwrightWorkerPssKb` | {'int': 4996} |
| `sandHostPssKb` | {'int': 4996} |
| `sessionSyncPssKb` | {'int': 4996} |
| `storeFusePssKb` | {'int': 4996} |
| `supervisorPssKb` | {'int': 4996} |
| `systemdJournaldPssKb` | {'int': 4996} |
| `systemdOtherPssKb` | {'int': 4996} |
| `trustAnchorsPssKb` | {'int': 4996} |
| `uaGovernorPssKb` | {'int': 4996} |
| `unrecognizedNodeProcesses` | {'int': 4996} |
| `unrecognizedNodePssKb` | {'int': 4996} |
| `unrecognizedOtherPssKb` | {'int': 4996} |
| `webBotAuthPssKb` | {'int': 4996} |
| `websockifyPssKb` | {'int': 4996} |
| `windowRouterPssKb` | {'int': 4996} |
| `x11vncPssKb` | {'int': 4996} |
| `xfcePanelPssKb` | {'int': 4996} |
| `xfwm4PssKb` | {'int': 4996} |
| `xvfbPssKb` | {'int': 4996} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1060} |
| `kind` | {'str': 1060} |
| `source` | {'str': 1060} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4996 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
