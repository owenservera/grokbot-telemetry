# sandbox_telemetry_parse — 2027-01-01 07:25:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5870351 lines=8379
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3787 |
| `process_role_sample` | 3787 |
| `store_fuse_start` | 793 |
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
| `chromeBrowserPssKb` | {'int': 3787} |
| `chromeGpuPssKb` | {'int': 3787} |
| `chromeOtherPssKb` | {'int': 3787} |
| `chromeProcesses` | {'int': 3787} |
| `chromeProfiles` | {'int': 3787} |
| `chromeRendererMaxPssKb` | {'int': 3787} |
| `chromeRendererPssKb` | {'int': 3787} |
| `chromeRenderers` | {'int': 3787} |
| `chromeTabs` | {'int': 3787} |
| `chromeTabsProbedProfiles` | {'int': 3787} |
| `chromeUtilityPssKb` | {'int': 3787} |
| `desktopPssKb` | {'int': 3787} |
| `hostPssKb` | {'int': 3787} |
| `initMode` | {'str': 3787} |
| `kind` | {'str': 3787} |
| `memAvailableKb` | {'int': 3787} |
| `memTotalKb` | {'int': 3787} |
| `memoryTuning` | {'bool': 3787} |
| `otherPssKb` | {'int': 3787} |
| `processes` | {'int': 3787} |
| `pssFallbackProcesses` | {'int': 3787} |
| `pssShmemKb` | {'int': 3787} |
| `shmemKb` | {'int': 3787} |
| `systemdProcesses` | {'int': 3787} |
| `systemdPssKb` | {'int': 3787} |
| `tmpfsDevShmKb` | {'int': 3787} |
| `tmpfsOtherKb` | {'int': 3787} |
| `tmpfsRunKb` | {'int': 3787} |
| `tmpfsRunUserKb` | {'int': 3787} |
| `tmpfsTailnetKb` | {'int': 3787} |
| `tmpfsTotalUsedKb` | {'int': 3787} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3787} |
| `boundedLogPssKb` | {'int': 3787} |
| `boxNodeOtherPssKb` | {'int': 3787} |
| `boxSystemPssKb` | {'int': 3787} |
| `cookiePersistPssKb` | {'int': 3787} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3787} |
| `desktopOtherPssKb` | {'int': 3787} |
| `egressTunnelPssKb` | {'int': 3787} |
| `execDaemonPrimaryPssKb` | {'int': 3787} |
| `execDaemonWindowProcesses` | {'int': 3787} |
| `execDaemonWindowPssKb` | {'int': 3787} |
| `exitWatchPssKb` | {'int': 3787} |
| `kind` | {'str': 3787} |
| `memoryTuning` | {'bool': 3787} |
| `memoryWatchPssKb` | {'int': 3787} |
| `picomPssKb` | {'int': 3787} |
| `playwrightServerPssKb` | {'int': 3787} |
| `playwrightWorkerPssKb` | {'int': 3787} |
| `sandHostPssKb` | {'int': 3787} |
| `sessionSyncPssKb` | {'int': 3787} |
| `storeFusePssKb` | {'int': 3787} |
| `supervisorPssKb` | {'int': 3787} |
| `systemdJournaldPssKb` | {'int': 3787} |
| `systemdOtherPssKb` | {'int': 3787} |
| `trustAnchorsPssKb` | {'int': 3787} |
| `uaGovernorPssKb` | {'int': 3787} |
| `unrecognizedNodeProcesses` | {'int': 3787} |
| `unrecognizedNodePssKb` | {'int': 3787} |
| `unrecognizedOtherPssKb` | {'int': 3787} |
| `webBotAuthPssKb` | {'int': 3787} |
| `websockifyPssKb` | {'int': 3787} |
| `windowRouterPssKb` | {'int': 3787} |
| `x11vncPssKb` | {'int': 3787} |
| `xfcePanelPssKb` | {'int': 3787} |
| `xfwm4PssKb` | {'int': 3787} |
| `xvfbPssKb` | {'int': 3787} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 793} |
| `kind` | {'str': 793} |
| `source` | {'str': 793} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3787 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
