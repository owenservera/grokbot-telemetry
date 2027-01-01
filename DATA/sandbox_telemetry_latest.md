# sandbox_telemetry_parse — 2027-01-01 02:04:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5510326 lines=7861
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3555 |
| `process_role_sample` | 3555 |
| `store_fuse_start` | 739 |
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
| `chromeBrowserPssKb` | {'int': 3555} |
| `chromeGpuPssKb` | {'int': 3555} |
| `chromeOtherPssKb` | {'int': 3555} |
| `chromeProcesses` | {'int': 3555} |
| `chromeProfiles` | {'int': 3555} |
| `chromeRendererMaxPssKb` | {'int': 3555} |
| `chromeRendererPssKb` | {'int': 3555} |
| `chromeRenderers` | {'int': 3555} |
| `chromeTabs` | {'int': 3555} |
| `chromeTabsProbedProfiles` | {'int': 3555} |
| `chromeUtilityPssKb` | {'int': 3555} |
| `desktopPssKb` | {'int': 3555} |
| `hostPssKb` | {'int': 3555} |
| `initMode` | {'str': 3555} |
| `kind` | {'str': 3555} |
| `memAvailableKb` | {'int': 3555} |
| `memTotalKb` | {'int': 3555} |
| `memoryTuning` | {'bool': 3555} |
| `otherPssKb` | {'int': 3555} |
| `processes` | {'int': 3555} |
| `pssFallbackProcesses` | {'int': 3555} |
| `pssShmemKb` | {'int': 3555} |
| `shmemKb` | {'int': 3555} |
| `systemdProcesses` | {'int': 3555} |
| `systemdPssKb` | {'int': 3555} |
| `tmpfsDevShmKb` | {'int': 3555} |
| `tmpfsOtherKb` | {'int': 3555} |
| `tmpfsRunKb` | {'int': 3555} |
| `tmpfsRunUserKb` | {'int': 3555} |
| `tmpfsTailnetKb` | {'int': 3555} |
| `tmpfsTotalUsedKb` | {'int': 3555} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3555} |
| `boundedLogPssKb` | {'int': 3555} |
| `boxNodeOtherPssKb` | {'int': 3555} |
| `boxSystemPssKb` | {'int': 3555} |
| `cookiePersistPssKb` | {'int': 3555} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3555} |
| `desktopOtherPssKb` | {'int': 3555} |
| `egressTunnelPssKb` | {'int': 3555} |
| `execDaemonPrimaryPssKb` | {'int': 3555} |
| `execDaemonWindowProcesses` | {'int': 3555} |
| `execDaemonWindowPssKb` | {'int': 3555} |
| `exitWatchPssKb` | {'int': 3555} |
| `kind` | {'str': 3555} |
| `memoryTuning` | {'bool': 3555} |
| `memoryWatchPssKb` | {'int': 3555} |
| `picomPssKb` | {'int': 3555} |
| `playwrightServerPssKb` | {'int': 3555} |
| `playwrightWorkerPssKb` | {'int': 3555} |
| `sandHostPssKb` | {'int': 3555} |
| `sessionSyncPssKb` | {'int': 3555} |
| `storeFusePssKb` | {'int': 3555} |
| `supervisorPssKb` | {'int': 3555} |
| `systemdJournaldPssKb` | {'int': 3555} |
| `systemdOtherPssKb` | {'int': 3555} |
| `trustAnchorsPssKb` | {'int': 3555} |
| `uaGovernorPssKb` | {'int': 3555} |
| `unrecognizedNodeProcesses` | {'int': 3555} |
| `unrecognizedNodePssKb` | {'int': 3555} |
| `unrecognizedOtherPssKb` | {'int': 3555} |
| `webBotAuthPssKb` | {'int': 3555} |
| `websockifyPssKb` | {'int': 3555} |
| `windowRouterPssKb` | {'int': 3555} |
| `x11vncPssKb` | {'int': 3555} |
| `xfcePanelPssKb` | {'int': 3555} |
| `xfwm4PssKb` | {'int': 3555} |
| `xvfbPssKb` | {'int': 3555} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 739} |
| `kind` | {'str': 739} |
| `source` | {'str': 739} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3555 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
