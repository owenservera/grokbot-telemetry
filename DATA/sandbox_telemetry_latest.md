# sandbox_telemetry_parse — 2027-01-01 23:57:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6905335 lines=9870
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4454 |
| `process_role_sample` | 4454 |
| `store_fuse_start` | 950 |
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
| `chromeBrowserPssKb` | {'int': 4454} |
| `chromeGpuPssKb` | {'int': 4454} |
| `chromeOtherPssKb` | {'int': 4454} |
| `chromeProcesses` | {'int': 4454} |
| `chromeProfiles` | {'int': 4454} |
| `chromeRendererMaxPssKb` | {'int': 4454} |
| `chromeRendererPssKb` | {'int': 4454} |
| `chromeRenderers` | {'int': 4454} |
| `chromeTabs` | {'int': 4454} |
| `chromeTabsProbedProfiles` | {'int': 4454} |
| `chromeUtilityPssKb` | {'int': 4454} |
| `desktopPssKb` | {'int': 4454} |
| `hostPssKb` | {'int': 4454} |
| `initMode` | {'str': 4454} |
| `kind` | {'str': 4454} |
| `memAvailableKb` | {'int': 4454} |
| `memTotalKb` | {'int': 4454} |
| `memoryTuning` | {'bool': 4454} |
| `otherPssKb` | {'int': 4454} |
| `processes` | {'int': 4454} |
| `pssFallbackProcesses` | {'int': 4454} |
| `pssShmemKb` | {'int': 4454} |
| `shmemKb` | {'int': 4454} |
| `systemdProcesses` | {'int': 4454} |
| `systemdPssKb` | {'int': 4454} |
| `tmpfsDevShmKb` | {'int': 4454} |
| `tmpfsOtherKb` | {'int': 4454} |
| `tmpfsRunKb` | {'int': 4454} |
| `tmpfsRunUserKb` | {'int': 4454} |
| `tmpfsTailnetKb` | {'int': 4454} |
| `tmpfsTotalUsedKb` | {'int': 4454} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4454} |
| `boundedLogPssKb` | {'int': 4454} |
| `boxNodeOtherPssKb` | {'int': 4454} |
| `boxSystemPssKb` | {'int': 4454} |
| `cookiePersistPssKb` | {'int': 4454} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4454} |
| `desktopOtherPssKb` | {'int': 4454} |
| `egressTunnelPssKb` | {'int': 4454} |
| `execDaemonPrimaryPssKb` | {'int': 4454} |
| `execDaemonWindowProcesses` | {'int': 4454} |
| `execDaemonWindowPssKb` | {'int': 4454} |
| `exitWatchPssKb` | {'int': 4454} |
| `kind` | {'str': 4454} |
| `memoryTuning` | {'bool': 4454} |
| `memoryWatchPssKb` | {'int': 4454} |
| `picomPssKb` | {'int': 4454} |
| `playwrightServerPssKb` | {'int': 4454} |
| `playwrightWorkerPssKb` | {'int': 4454} |
| `sandHostPssKb` | {'int': 4454} |
| `sessionSyncPssKb` | {'int': 4454} |
| `storeFusePssKb` | {'int': 4454} |
| `supervisorPssKb` | {'int': 4454} |
| `systemdJournaldPssKb` | {'int': 4454} |
| `systemdOtherPssKb` | {'int': 4454} |
| `trustAnchorsPssKb` | {'int': 4454} |
| `uaGovernorPssKb` | {'int': 4454} |
| `unrecognizedNodeProcesses` | {'int': 4454} |
| `unrecognizedNodePssKb` | {'int': 4454} |
| `unrecognizedOtherPssKb` | {'int': 4454} |
| `webBotAuthPssKb` | {'int': 4454} |
| `websockifyPssKb` | {'int': 4454} |
| `windowRouterPssKb` | {'int': 4454} |
| `x11vncPssKb` | {'int': 4454} |
| `xfcePanelPssKb` | {'int': 4454} |
| `xfwm4PssKb` | {'int': 4454} |
| `xvfbPssKb` | {'int': 4454} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 950} |
| `kind` | {'str': 950} |
| `source` | {'str': 950} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4454 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
