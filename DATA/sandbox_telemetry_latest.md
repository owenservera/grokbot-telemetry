# sandbox_telemetry_parse — 2027-01-01 00:14:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5398622 lines=7700
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3483 |
| `process_role_sample` | 3483 |
| `store_fuse_start` | 722 |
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
| `chromeBrowserPssKb` | {'int': 3483} |
| `chromeGpuPssKb` | {'int': 3483} |
| `chromeOtherPssKb` | {'int': 3483} |
| `chromeProcesses` | {'int': 3483} |
| `chromeProfiles` | {'int': 3483} |
| `chromeRendererMaxPssKb` | {'int': 3483} |
| `chromeRendererPssKb` | {'int': 3483} |
| `chromeRenderers` | {'int': 3483} |
| `chromeTabs` | {'int': 3483} |
| `chromeTabsProbedProfiles` | {'int': 3483} |
| `chromeUtilityPssKb` | {'int': 3483} |
| `desktopPssKb` | {'int': 3483} |
| `hostPssKb` | {'int': 3483} |
| `initMode` | {'str': 3483} |
| `kind` | {'str': 3483} |
| `memAvailableKb` | {'int': 3483} |
| `memTotalKb` | {'int': 3483} |
| `memoryTuning` | {'bool': 3483} |
| `otherPssKb` | {'int': 3483} |
| `processes` | {'int': 3483} |
| `pssFallbackProcesses` | {'int': 3483} |
| `pssShmemKb` | {'int': 3483} |
| `shmemKb` | {'int': 3483} |
| `systemdProcesses` | {'int': 3483} |
| `systemdPssKb` | {'int': 3483} |
| `tmpfsDevShmKb` | {'int': 3483} |
| `tmpfsOtherKb` | {'int': 3483} |
| `tmpfsRunKb` | {'int': 3483} |
| `tmpfsRunUserKb` | {'int': 3483} |
| `tmpfsTailnetKb` | {'int': 3483} |
| `tmpfsTotalUsedKb` | {'int': 3483} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3483} |
| `boundedLogPssKb` | {'int': 3483} |
| `boxNodeOtherPssKb` | {'int': 3483} |
| `boxSystemPssKb` | {'int': 3483} |
| `cookiePersistPssKb` | {'int': 3483} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3483} |
| `desktopOtherPssKb` | {'int': 3483} |
| `egressTunnelPssKb` | {'int': 3483} |
| `execDaemonPrimaryPssKb` | {'int': 3483} |
| `execDaemonWindowProcesses` | {'int': 3483} |
| `execDaemonWindowPssKb` | {'int': 3483} |
| `exitWatchPssKb` | {'int': 3483} |
| `kind` | {'str': 3483} |
| `memoryTuning` | {'bool': 3483} |
| `memoryWatchPssKb` | {'int': 3483} |
| `picomPssKb` | {'int': 3483} |
| `playwrightServerPssKb` | {'int': 3483} |
| `playwrightWorkerPssKb` | {'int': 3483} |
| `sandHostPssKb` | {'int': 3483} |
| `sessionSyncPssKb` | {'int': 3483} |
| `storeFusePssKb` | {'int': 3483} |
| `supervisorPssKb` | {'int': 3483} |
| `systemdJournaldPssKb` | {'int': 3483} |
| `systemdOtherPssKb` | {'int': 3483} |
| `trustAnchorsPssKb` | {'int': 3483} |
| `uaGovernorPssKb` | {'int': 3483} |
| `unrecognizedNodeProcesses` | {'int': 3483} |
| `unrecognizedNodePssKb` | {'int': 3483} |
| `unrecognizedOtherPssKb` | {'int': 3483} |
| `webBotAuthPssKb` | {'int': 3483} |
| `websockifyPssKb` | {'int': 3483} |
| `windowRouterPssKb` | {'int': 3483} |
| `x11vncPssKb` | {'int': 3483} |
| `xfcePanelPssKb` | {'int': 3483} |
| `xfwm4PssKb` | {'int': 3483} |
| `xvfbPssKb` | {'int': 3483} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 722} |
| `kind` | {'str': 722} |
| `source` | {'str': 722} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3483 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
