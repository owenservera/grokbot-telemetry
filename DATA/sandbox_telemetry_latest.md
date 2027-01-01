# sandbox_telemetry_parse — 2027-01-01 07:40:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5884454 lines=8401
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3796 |
| `process_role_sample` | 3796 |
| `store_fuse_start` | 797 |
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
| `chromeBrowserPssKb` | {'int': 3796} |
| `chromeGpuPssKb` | {'int': 3796} |
| `chromeOtherPssKb` | {'int': 3796} |
| `chromeProcesses` | {'int': 3796} |
| `chromeProfiles` | {'int': 3796} |
| `chromeRendererMaxPssKb` | {'int': 3796} |
| `chromeRendererPssKb` | {'int': 3796} |
| `chromeRenderers` | {'int': 3796} |
| `chromeTabs` | {'int': 3796} |
| `chromeTabsProbedProfiles` | {'int': 3796} |
| `chromeUtilityPssKb` | {'int': 3796} |
| `desktopPssKb` | {'int': 3796} |
| `hostPssKb` | {'int': 3796} |
| `initMode` | {'str': 3796} |
| `kind` | {'str': 3796} |
| `memAvailableKb` | {'int': 3796} |
| `memTotalKb` | {'int': 3796} |
| `memoryTuning` | {'bool': 3796} |
| `otherPssKb` | {'int': 3796} |
| `processes` | {'int': 3796} |
| `pssFallbackProcesses` | {'int': 3796} |
| `pssShmemKb` | {'int': 3796} |
| `shmemKb` | {'int': 3796} |
| `systemdProcesses` | {'int': 3796} |
| `systemdPssKb` | {'int': 3796} |
| `tmpfsDevShmKb` | {'int': 3796} |
| `tmpfsOtherKb` | {'int': 3796} |
| `tmpfsRunKb` | {'int': 3796} |
| `tmpfsRunUserKb` | {'int': 3796} |
| `tmpfsTailnetKb` | {'int': 3796} |
| `tmpfsTotalUsedKb` | {'int': 3796} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3796} |
| `boundedLogPssKb` | {'int': 3796} |
| `boxNodeOtherPssKb` | {'int': 3796} |
| `boxSystemPssKb` | {'int': 3796} |
| `cookiePersistPssKb` | {'int': 3796} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3796} |
| `desktopOtherPssKb` | {'int': 3796} |
| `egressTunnelPssKb` | {'int': 3796} |
| `execDaemonPrimaryPssKb` | {'int': 3796} |
| `execDaemonWindowProcesses` | {'int': 3796} |
| `execDaemonWindowPssKb` | {'int': 3796} |
| `exitWatchPssKb` | {'int': 3796} |
| `kind` | {'str': 3796} |
| `memoryTuning` | {'bool': 3796} |
| `memoryWatchPssKb` | {'int': 3796} |
| `picomPssKb` | {'int': 3796} |
| `playwrightServerPssKb` | {'int': 3796} |
| `playwrightWorkerPssKb` | {'int': 3796} |
| `sandHostPssKb` | {'int': 3796} |
| `sessionSyncPssKb` | {'int': 3796} |
| `storeFusePssKb` | {'int': 3796} |
| `supervisorPssKb` | {'int': 3796} |
| `systemdJournaldPssKb` | {'int': 3796} |
| `systemdOtherPssKb` | {'int': 3796} |
| `trustAnchorsPssKb` | {'int': 3796} |
| `uaGovernorPssKb` | {'int': 3796} |
| `unrecognizedNodeProcesses` | {'int': 3796} |
| `unrecognizedNodePssKb` | {'int': 3796} |
| `unrecognizedOtherPssKb` | {'int': 3796} |
| `webBotAuthPssKb` | {'int': 3796} |
| `websockifyPssKb` | {'int': 3796} |
| `windowRouterPssKb` | {'int': 3796} |
| `x11vncPssKb` | {'int': 3796} |
| `xfcePanelPssKb` | {'int': 3796} |
| `xfwm4PssKb` | {'int': 3796} |
| `xvfbPssKb` | {'int': 3796} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 797} |
| `kind` | {'str': 797} |
| `source` | {'str': 797} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3796 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
