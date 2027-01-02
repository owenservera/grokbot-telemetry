# sandbox_telemetry_parse — 2027-01-02 12:03:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7708072 lines=11012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4972 |
| `process_role_sample` | 4972 |
| `store_fuse_start` | 1056 |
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
| `chromeBrowserPssKb` | {'int': 4972} |
| `chromeGpuPssKb` | {'int': 4972} |
| `chromeOtherPssKb` | {'int': 4972} |
| `chromeProcesses` | {'int': 4972} |
| `chromeProfiles` | {'int': 4972} |
| `chromeRendererMaxPssKb` | {'int': 4972} |
| `chromeRendererPssKb` | {'int': 4972} |
| `chromeRenderers` | {'int': 4972} |
| `chromeTabs` | {'int': 4972} |
| `chromeTabsProbedProfiles` | {'int': 4972} |
| `chromeUtilityPssKb` | {'int': 4972} |
| `desktopPssKb` | {'int': 4972} |
| `hostPssKb` | {'int': 4972} |
| `initMode` | {'str': 4972} |
| `kind` | {'str': 4972} |
| `memAvailableKb` | {'int': 4972} |
| `memTotalKb` | {'int': 4972} |
| `memoryTuning` | {'bool': 4972} |
| `otherPssKb` | {'int': 4972} |
| `processes` | {'int': 4972} |
| `pssFallbackProcesses` | {'int': 4972} |
| `pssShmemKb` | {'int': 4972} |
| `shmemKb` | {'int': 4972} |
| `systemdProcesses` | {'int': 4972} |
| `systemdPssKb` | {'int': 4972} |
| `tmpfsDevShmKb` | {'int': 4972} |
| `tmpfsOtherKb` | {'int': 4972} |
| `tmpfsRunKb` | {'int': 4972} |
| `tmpfsRunUserKb` | {'int': 4972} |
| `tmpfsTailnetKb` | {'int': 4972} |
| `tmpfsTotalUsedKb` | {'int': 4972} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4972} |
| `boundedLogPssKb` | {'int': 4972} |
| `boxNodeOtherPssKb` | {'int': 4972} |
| `boxSystemPssKb` | {'int': 4972} |
| `cookiePersistPssKb` | {'int': 4972} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4972} |
| `desktopOtherPssKb` | {'int': 4972} |
| `egressTunnelPssKb` | {'int': 4972} |
| `execDaemonPrimaryPssKb` | {'int': 4972} |
| `execDaemonWindowProcesses` | {'int': 4972} |
| `execDaemonWindowPssKb` | {'int': 4972} |
| `exitWatchPssKb` | {'int': 4972} |
| `kind` | {'str': 4972} |
| `memoryTuning` | {'bool': 4972} |
| `memoryWatchPssKb` | {'int': 4972} |
| `picomPssKb` | {'int': 4972} |
| `playwrightServerPssKb` | {'int': 4972} |
| `playwrightWorkerPssKb` | {'int': 4972} |
| `sandHostPssKb` | {'int': 4972} |
| `sessionSyncPssKb` | {'int': 4972} |
| `storeFusePssKb` | {'int': 4972} |
| `supervisorPssKb` | {'int': 4972} |
| `systemdJournaldPssKb` | {'int': 4972} |
| `systemdOtherPssKb` | {'int': 4972} |
| `trustAnchorsPssKb` | {'int': 4972} |
| `uaGovernorPssKb` | {'int': 4972} |
| `unrecognizedNodeProcesses` | {'int': 4972} |
| `unrecognizedNodePssKb` | {'int': 4972} |
| `unrecognizedOtherPssKb` | {'int': 4972} |
| `webBotAuthPssKb` | {'int': 4972} |
| `websockifyPssKb` | {'int': 4972} |
| `windowRouterPssKb` | {'int': 4972} |
| `x11vncPssKb` | {'int': 4972} |
| `xfcePanelPssKb` | {'int': 4972} |
| `xfwm4PssKb` | {'int': 4972} |
| `xvfbPssKb` | {'int': 4972} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1056} |
| `kind` | {'str': 1056} |
| `source` | {'str': 1056} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4972 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
