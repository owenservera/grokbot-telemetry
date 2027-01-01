# sandbox_telemetry_parse — 2027-01-01 19:49:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6651110 lines=9507
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4290 |
| `process_role_sample` | 4290 |
| `store_fuse_start` | 915 |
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
| `chromeBrowserPssKb` | {'int': 4290} |
| `chromeGpuPssKb` | {'int': 4290} |
| `chromeOtherPssKb` | {'int': 4290} |
| `chromeProcesses` | {'int': 4290} |
| `chromeProfiles` | {'int': 4290} |
| `chromeRendererMaxPssKb` | {'int': 4290} |
| `chromeRendererPssKb` | {'int': 4290} |
| `chromeRenderers` | {'int': 4290} |
| `chromeTabs` | {'int': 4290} |
| `chromeTabsProbedProfiles` | {'int': 4290} |
| `chromeUtilityPssKb` | {'int': 4290} |
| `desktopPssKb` | {'int': 4290} |
| `hostPssKb` | {'int': 4290} |
| `initMode` | {'str': 4290} |
| `kind` | {'str': 4290} |
| `memAvailableKb` | {'int': 4290} |
| `memTotalKb` | {'int': 4290} |
| `memoryTuning` | {'bool': 4290} |
| `otherPssKb` | {'int': 4290} |
| `processes` | {'int': 4290} |
| `pssFallbackProcesses` | {'int': 4290} |
| `pssShmemKb` | {'int': 4290} |
| `shmemKb` | {'int': 4290} |
| `systemdProcesses` | {'int': 4290} |
| `systemdPssKb` | {'int': 4290} |
| `tmpfsDevShmKb` | {'int': 4290} |
| `tmpfsOtherKb` | {'int': 4290} |
| `tmpfsRunKb` | {'int': 4290} |
| `tmpfsRunUserKb` | {'int': 4290} |
| `tmpfsTailnetKb` | {'int': 4290} |
| `tmpfsTotalUsedKb` | {'int': 4290} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4290} |
| `boundedLogPssKb` | {'int': 4290} |
| `boxNodeOtherPssKb` | {'int': 4290} |
| `boxSystemPssKb` | {'int': 4290} |
| `cookiePersistPssKb` | {'int': 4290} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4290} |
| `desktopOtherPssKb` | {'int': 4290} |
| `egressTunnelPssKb` | {'int': 4290} |
| `execDaemonPrimaryPssKb` | {'int': 4290} |
| `execDaemonWindowProcesses` | {'int': 4290} |
| `execDaemonWindowPssKb` | {'int': 4290} |
| `exitWatchPssKb` | {'int': 4290} |
| `kind` | {'str': 4290} |
| `memoryTuning` | {'bool': 4290} |
| `memoryWatchPssKb` | {'int': 4290} |
| `picomPssKb` | {'int': 4290} |
| `playwrightServerPssKb` | {'int': 4290} |
| `playwrightWorkerPssKb` | {'int': 4290} |
| `sandHostPssKb` | {'int': 4290} |
| `sessionSyncPssKb` | {'int': 4290} |
| `storeFusePssKb` | {'int': 4290} |
| `supervisorPssKb` | {'int': 4290} |
| `systemdJournaldPssKb` | {'int': 4290} |
| `systemdOtherPssKb` | {'int': 4290} |
| `trustAnchorsPssKb` | {'int': 4290} |
| `uaGovernorPssKb` | {'int': 4290} |
| `unrecognizedNodeProcesses` | {'int': 4290} |
| `unrecognizedNodePssKb` | {'int': 4290} |
| `unrecognizedOtherPssKb` | {'int': 4290} |
| `webBotAuthPssKb` | {'int': 4290} |
| `websockifyPssKb` | {'int': 4290} |
| `windowRouterPssKb` | {'int': 4290} |
| `x11vncPssKb` | {'int': 4290} |
| `xfcePanelPssKb` | {'int': 4290} |
| `xfwm4PssKb` | {'int': 4290} |
| `xvfbPssKb` | {'int': 4290} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 915} |
| `kind` | {'str': 915} |
| `source` | {'str': 915} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4290 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
