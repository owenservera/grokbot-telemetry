# sandbox_telemetry_parse — 2027-01-01 16:41:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6462796 lines=9229
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4169 |
| `process_role_sample` | 4169 |
| `store_fuse_start` | 879 |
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
| `chromeBrowserPssKb` | {'int': 4169} |
| `chromeGpuPssKb` | {'int': 4169} |
| `chromeOtherPssKb` | {'int': 4169} |
| `chromeProcesses` | {'int': 4169} |
| `chromeProfiles` | {'int': 4169} |
| `chromeRendererMaxPssKb` | {'int': 4169} |
| `chromeRendererPssKb` | {'int': 4169} |
| `chromeRenderers` | {'int': 4169} |
| `chromeTabs` | {'int': 4169} |
| `chromeTabsProbedProfiles` | {'int': 4169} |
| `chromeUtilityPssKb` | {'int': 4169} |
| `desktopPssKb` | {'int': 4169} |
| `hostPssKb` | {'int': 4169} |
| `initMode` | {'str': 4169} |
| `kind` | {'str': 4169} |
| `memAvailableKb` | {'int': 4169} |
| `memTotalKb` | {'int': 4169} |
| `memoryTuning` | {'bool': 4169} |
| `otherPssKb` | {'int': 4169} |
| `processes` | {'int': 4169} |
| `pssFallbackProcesses` | {'int': 4169} |
| `pssShmemKb` | {'int': 4169} |
| `shmemKb` | {'int': 4169} |
| `systemdProcesses` | {'int': 4169} |
| `systemdPssKb` | {'int': 4169} |
| `tmpfsDevShmKb` | {'int': 4169} |
| `tmpfsOtherKb` | {'int': 4169} |
| `tmpfsRunKb` | {'int': 4169} |
| `tmpfsRunUserKb` | {'int': 4169} |
| `tmpfsTailnetKb` | {'int': 4169} |
| `tmpfsTotalUsedKb` | {'int': 4169} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4169} |
| `boundedLogPssKb` | {'int': 4169} |
| `boxNodeOtherPssKb` | {'int': 4169} |
| `boxSystemPssKb` | {'int': 4169} |
| `cookiePersistPssKb` | {'int': 4169} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4169} |
| `desktopOtherPssKb` | {'int': 4169} |
| `egressTunnelPssKb` | {'int': 4169} |
| `execDaemonPrimaryPssKb` | {'int': 4169} |
| `execDaemonWindowProcesses` | {'int': 4169} |
| `execDaemonWindowPssKb` | {'int': 4169} |
| `exitWatchPssKb` | {'int': 4169} |
| `kind` | {'str': 4169} |
| `memoryTuning` | {'bool': 4169} |
| `memoryWatchPssKb` | {'int': 4169} |
| `picomPssKb` | {'int': 4169} |
| `playwrightServerPssKb` | {'int': 4169} |
| `playwrightWorkerPssKb` | {'int': 4169} |
| `sandHostPssKb` | {'int': 4169} |
| `sessionSyncPssKb` | {'int': 4169} |
| `storeFusePssKb` | {'int': 4169} |
| `supervisorPssKb` | {'int': 4169} |
| `systemdJournaldPssKb` | {'int': 4169} |
| `systemdOtherPssKb` | {'int': 4169} |
| `trustAnchorsPssKb` | {'int': 4169} |
| `uaGovernorPssKb` | {'int': 4169} |
| `unrecognizedNodeProcesses` | {'int': 4169} |
| `unrecognizedNodePssKb` | {'int': 4169} |
| `unrecognizedOtherPssKb` | {'int': 4169} |
| `webBotAuthPssKb` | {'int': 4169} |
| `websockifyPssKb` | {'int': 4169} |
| `windowRouterPssKb` | {'int': 4169} |
| `x11vncPssKb` | {'int': 4169} |
| `xfcePanelPssKb` | {'int': 4169} |
| `xfwm4PssKb` | {'int': 4169} |
| `xvfbPssKb` | {'int': 4169} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 879} |
| `kind` | {'str': 879} |
| `source` | {'str': 879} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4169 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
