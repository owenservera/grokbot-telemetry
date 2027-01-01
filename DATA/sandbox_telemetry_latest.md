# sandbox_telemetry_parse — 2027-01-01 05:18:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5720006 lines=8165
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3690 |
| `process_role_sample` | 3690 |
| `store_fuse_start` | 773 |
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
| `chromeBrowserPssKb` | {'int': 3690} |
| `chromeGpuPssKb` | {'int': 3690} |
| `chromeOtherPssKb` | {'int': 3690} |
| `chromeProcesses` | {'int': 3690} |
| `chromeProfiles` | {'int': 3690} |
| `chromeRendererMaxPssKb` | {'int': 3690} |
| `chromeRendererPssKb` | {'int': 3690} |
| `chromeRenderers` | {'int': 3690} |
| `chromeTabs` | {'int': 3690} |
| `chromeTabsProbedProfiles` | {'int': 3690} |
| `chromeUtilityPssKb` | {'int': 3690} |
| `desktopPssKb` | {'int': 3690} |
| `hostPssKb` | {'int': 3690} |
| `initMode` | {'str': 3690} |
| `kind` | {'str': 3690} |
| `memAvailableKb` | {'int': 3690} |
| `memTotalKb` | {'int': 3690} |
| `memoryTuning` | {'bool': 3690} |
| `otherPssKb` | {'int': 3690} |
| `processes` | {'int': 3690} |
| `pssFallbackProcesses` | {'int': 3690} |
| `pssShmemKb` | {'int': 3690} |
| `shmemKb` | {'int': 3690} |
| `systemdProcesses` | {'int': 3690} |
| `systemdPssKb` | {'int': 3690} |
| `tmpfsDevShmKb` | {'int': 3690} |
| `tmpfsOtherKb` | {'int': 3690} |
| `tmpfsRunKb` | {'int': 3690} |
| `tmpfsRunUserKb` | {'int': 3690} |
| `tmpfsTailnetKb` | {'int': 3690} |
| `tmpfsTotalUsedKb` | {'int': 3690} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3690} |
| `boundedLogPssKb` | {'int': 3690} |
| `boxNodeOtherPssKb` | {'int': 3690} |
| `boxSystemPssKb` | {'int': 3690} |
| `cookiePersistPssKb` | {'int': 3690} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3690} |
| `desktopOtherPssKb` | {'int': 3690} |
| `egressTunnelPssKb` | {'int': 3690} |
| `execDaemonPrimaryPssKb` | {'int': 3690} |
| `execDaemonWindowProcesses` | {'int': 3690} |
| `execDaemonWindowPssKb` | {'int': 3690} |
| `exitWatchPssKb` | {'int': 3690} |
| `kind` | {'str': 3690} |
| `memoryTuning` | {'bool': 3690} |
| `memoryWatchPssKb` | {'int': 3690} |
| `picomPssKb` | {'int': 3690} |
| `playwrightServerPssKb` | {'int': 3690} |
| `playwrightWorkerPssKb` | {'int': 3690} |
| `sandHostPssKb` | {'int': 3690} |
| `sessionSyncPssKb` | {'int': 3690} |
| `storeFusePssKb` | {'int': 3690} |
| `supervisorPssKb` | {'int': 3690} |
| `systemdJournaldPssKb` | {'int': 3690} |
| `systemdOtherPssKb` | {'int': 3690} |
| `trustAnchorsPssKb` | {'int': 3690} |
| `uaGovernorPssKb` | {'int': 3690} |
| `unrecognizedNodeProcesses` | {'int': 3690} |
| `unrecognizedNodePssKb` | {'int': 3690} |
| `unrecognizedOtherPssKb` | {'int': 3690} |
| `webBotAuthPssKb` | {'int': 3690} |
| `websockifyPssKb` | {'int': 3690} |
| `windowRouterPssKb` | {'int': 3690} |
| `x11vncPssKb` | {'int': 3690} |
| `xfcePanelPssKb` | {'int': 3690} |
| `xfwm4PssKb` | {'int': 3690} |
| `xvfbPssKb` | {'int': 3690} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 773} |
| `kind` | {'str': 773} |
| `source` | {'str': 773} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3690 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
