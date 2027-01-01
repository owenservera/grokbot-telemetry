# sandbox_telemetry_parse — 2027-01-01 09:10:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5974611 lines=8533
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3854 |
| `process_role_sample` | 3854 |
| `store_fuse_start` | 813 |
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
| `chromeBrowserPssKb` | {'int': 3854} |
| `chromeGpuPssKb` | {'int': 3854} |
| `chromeOtherPssKb` | {'int': 3854} |
| `chromeProcesses` | {'int': 3854} |
| `chromeProfiles` | {'int': 3854} |
| `chromeRendererMaxPssKb` | {'int': 3854} |
| `chromeRendererPssKb` | {'int': 3854} |
| `chromeRenderers` | {'int': 3854} |
| `chromeTabs` | {'int': 3854} |
| `chromeTabsProbedProfiles` | {'int': 3854} |
| `chromeUtilityPssKb` | {'int': 3854} |
| `desktopPssKb` | {'int': 3854} |
| `hostPssKb` | {'int': 3854} |
| `initMode` | {'str': 3854} |
| `kind` | {'str': 3854} |
| `memAvailableKb` | {'int': 3854} |
| `memTotalKb` | {'int': 3854} |
| `memoryTuning` | {'bool': 3854} |
| `otherPssKb` | {'int': 3854} |
| `processes` | {'int': 3854} |
| `pssFallbackProcesses` | {'int': 3854} |
| `pssShmemKb` | {'int': 3854} |
| `shmemKb` | {'int': 3854} |
| `systemdProcesses` | {'int': 3854} |
| `systemdPssKb` | {'int': 3854} |
| `tmpfsDevShmKb` | {'int': 3854} |
| `tmpfsOtherKb` | {'int': 3854} |
| `tmpfsRunKb` | {'int': 3854} |
| `tmpfsRunUserKb` | {'int': 3854} |
| `tmpfsTailnetKb` | {'int': 3854} |
| `tmpfsTotalUsedKb` | {'int': 3854} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3854} |
| `boundedLogPssKb` | {'int': 3854} |
| `boxNodeOtherPssKb` | {'int': 3854} |
| `boxSystemPssKb` | {'int': 3854} |
| `cookiePersistPssKb` | {'int': 3854} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3854} |
| `desktopOtherPssKb` | {'int': 3854} |
| `egressTunnelPssKb` | {'int': 3854} |
| `execDaemonPrimaryPssKb` | {'int': 3854} |
| `execDaemonWindowProcesses` | {'int': 3854} |
| `execDaemonWindowPssKb` | {'int': 3854} |
| `exitWatchPssKb` | {'int': 3854} |
| `kind` | {'str': 3854} |
| `memoryTuning` | {'bool': 3854} |
| `memoryWatchPssKb` | {'int': 3854} |
| `picomPssKb` | {'int': 3854} |
| `playwrightServerPssKb` | {'int': 3854} |
| `playwrightWorkerPssKb` | {'int': 3854} |
| `sandHostPssKb` | {'int': 3854} |
| `sessionSyncPssKb` | {'int': 3854} |
| `storeFusePssKb` | {'int': 3854} |
| `supervisorPssKb` | {'int': 3854} |
| `systemdJournaldPssKb` | {'int': 3854} |
| `systemdOtherPssKb` | {'int': 3854} |
| `trustAnchorsPssKb` | {'int': 3854} |
| `uaGovernorPssKb` | {'int': 3854} |
| `unrecognizedNodeProcesses` | {'int': 3854} |
| `unrecognizedNodePssKb` | {'int': 3854} |
| `unrecognizedOtherPssKb` | {'int': 3854} |
| `webBotAuthPssKb` | {'int': 3854} |
| `websockifyPssKb` | {'int': 3854} |
| `windowRouterPssKb` | {'int': 3854} |
| `x11vncPssKb` | {'int': 3854} |
| `xfcePanelPssKb` | {'int': 3854} |
| `xfwm4PssKb` | {'int': 3854} |
| `xvfbPssKb` | {'int': 3854} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 813} |
| `kind` | {'str': 813} |
| `source` | {'str': 813} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3854 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
