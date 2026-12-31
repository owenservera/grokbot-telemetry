# sandbox_telemetry_parse — 2027-01-01 00:03:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5383217 lines=7679
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3473 |
| `process_role_sample` | 3473 |
| `store_fuse_start` | 721 |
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
| `chromeBrowserPssKb` | {'int': 3473} |
| `chromeGpuPssKb` | {'int': 3473} |
| `chromeOtherPssKb` | {'int': 3473} |
| `chromeProcesses` | {'int': 3473} |
| `chromeProfiles` | {'int': 3473} |
| `chromeRendererMaxPssKb` | {'int': 3473} |
| `chromeRendererPssKb` | {'int': 3473} |
| `chromeRenderers` | {'int': 3473} |
| `chromeTabs` | {'int': 3473} |
| `chromeTabsProbedProfiles` | {'int': 3473} |
| `chromeUtilityPssKb` | {'int': 3473} |
| `desktopPssKb` | {'int': 3473} |
| `hostPssKb` | {'int': 3473} |
| `initMode` | {'str': 3473} |
| `kind` | {'str': 3473} |
| `memAvailableKb` | {'int': 3473} |
| `memTotalKb` | {'int': 3473} |
| `memoryTuning` | {'bool': 3473} |
| `otherPssKb` | {'int': 3473} |
| `processes` | {'int': 3473} |
| `pssFallbackProcesses` | {'int': 3473} |
| `pssShmemKb` | {'int': 3473} |
| `shmemKb` | {'int': 3473} |
| `systemdProcesses` | {'int': 3473} |
| `systemdPssKb` | {'int': 3473} |
| `tmpfsDevShmKb` | {'int': 3473} |
| `tmpfsOtherKb` | {'int': 3473} |
| `tmpfsRunKb` | {'int': 3473} |
| `tmpfsRunUserKb` | {'int': 3473} |
| `tmpfsTailnetKb` | {'int': 3473} |
| `tmpfsTotalUsedKb` | {'int': 3473} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3473} |
| `boundedLogPssKb` | {'int': 3473} |
| `boxNodeOtherPssKb` | {'int': 3473} |
| `boxSystemPssKb` | {'int': 3473} |
| `cookiePersistPssKb` | {'int': 3473} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3473} |
| `desktopOtherPssKb` | {'int': 3473} |
| `egressTunnelPssKb` | {'int': 3473} |
| `execDaemonPrimaryPssKb` | {'int': 3473} |
| `execDaemonWindowProcesses` | {'int': 3473} |
| `execDaemonWindowPssKb` | {'int': 3473} |
| `exitWatchPssKb` | {'int': 3473} |
| `kind` | {'str': 3473} |
| `memoryTuning` | {'bool': 3473} |
| `memoryWatchPssKb` | {'int': 3473} |
| `picomPssKb` | {'int': 3473} |
| `playwrightServerPssKb` | {'int': 3473} |
| `playwrightWorkerPssKb` | {'int': 3473} |
| `sandHostPssKb` | {'int': 3473} |
| `sessionSyncPssKb` | {'int': 3473} |
| `storeFusePssKb` | {'int': 3473} |
| `supervisorPssKb` | {'int': 3473} |
| `systemdJournaldPssKb` | {'int': 3473} |
| `systemdOtherPssKb` | {'int': 3473} |
| `trustAnchorsPssKb` | {'int': 3473} |
| `uaGovernorPssKb` | {'int': 3473} |
| `unrecognizedNodeProcesses` | {'int': 3473} |
| `unrecognizedNodePssKb` | {'int': 3473} |
| `unrecognizedOtherPssKb` | {'int': 3473} |
| `webBotAuthPssKb` | {'int': 3473} |
| `websockifyPssKb` | {'int': 3473} |
| `windowRouterPssKb` | {'int': 3473} |
| `x11vncPssKb` | {'int': 3473} |
| `xfcePanelPssKb` | {'int': 3473} |
| `xfwm4PssKb` | {'int': 3473} |
| `xvfbPssKb` | {'int': 3473} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 721} |
| `kind` | {'str': 721} |
| `source` | {'str': 721} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3473 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
