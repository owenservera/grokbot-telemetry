# sandbox_telemetry_parse — 2027-01-01 09:26:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5988642 lines=8554
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3863 |
| `process_role_sample` | 3863 |
| `store_fuse_start` | 816 |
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
| `chromeBrowserPssKb` | {'int': 3863} |
| `chromeGpuPssKb` | {'int': 3863} |
| `chromeOtherPssKb` | {'int': 3863} |
| `chromeProcesses` | {'int': 3863} |
| `chromeProfiles` | {'int': 3863} |
| `chromeRendererMaxPssKb` | {'int': 3863} |
| `chromeRendererPssKb` | {'int': 3863} |
| `chromeRenderers` | {'int': 3863} |
| `chromeTabs` | {'int': 3863} |
| `chromeTabsProbedProfiles` | {'int': 3863} |
| `chromeUtilityPssKb` | {'int': 3863} |
| `desktopPssKb` | {'int': 3863} |
| `hostPssKb` | {'int': 3863} |
| `initMode` | {'str': 3863} |
| `kind` | {'str': 3863} |
| `memAvailableKb` | {'int': 3863} |
| `memTotalKb` | {'int': 3863} |
| `memoryTuning` | {'bool': 3863} |
| `otherPssKb` | {'int': 3863} |
| `processes` | {'int': 3863} |
| `pssFallbackProcesses` | {'int': 3863} |
| `pssShmemKb` | {'int': 3863} |
| `shmemKb` | {'int': 3863} |
| `systemdProcesses` | {'int': 3863} |
| `systemdPssKb` | {'int': 3863} |
| `tmpfsDevShmKb` | {'int': 3863} |
| `tmpfsOtherKb` | {'int': 3863} |
| `tmpfsRunKb` | {'int': 3863} |
| `tmpfsRunUserKb` | {'int': 3863} |
| `tmpfsTailnetKb` | {'int': 3863} |
| `tmpfsTotalUsedKb` | {'int': 3863} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3863} |
| `boundedLogPssKb` | {'int': 3863} |
| `boxNodeOtherPssKb` | {'int': 3863} |
| `boxSystemPssKb` | {'int': 3863} |
| `cookiePersistPssKb` | {'int': 3863} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3863} |
| `desktopOtherPssKb` | {'int': 3863} |
| `egressTunnelPssKb` | {'int': 3863} |
| `execDaemonPrimaryPssKb` | {'int': 3863} |
| `execDaemonWindowProcesses` | {'int': 3863} |
| `execDaemonWindowPssKb` | {'int': 3863} |
| `exitWatchPssKb` | {'int': 3863} |
| `kind` | {'str': 3863} |
| `memoryTuning` | {'bool': 3863} |
| `memoryWatchPssKb` | {'int': 3863} |
| `picomPssKb` | {'int': 3863} |
| `playwrightServerPssKb` | {'int': 3863} |
| `playwrightWorkerPssKb` | {'int': 3863} |
| `sandHostPssKb` | {'int': 3863} |
| `sessionSyncPssKb` | {'int': 3863} |
| `storeFusePssKb` | {'int': 3863} |
| `supervisorPssKb` | {'int': 3863} |
| `systemdJournaldPssKb` | {'int': 3863} |
| `systemdOtherPssKb` | {'int': 3863} |
| `trustAnchorsPssKb` | {'int': 3863} |
| `uaGovernorPssKb` | {'int': 3863} |
| `unrecognizedNodeProcesses` | {'int': 3863} |
| `unrecognizedNodePssKb` | {'int': 3863} |
| `unrecognizedOtherPssKb` | {'int': 3863} |
| `webBotAuthPssKb` | {'int': 3863} |
| `websockifyPssKb` | {'int': 3863} |
| `windowRouterPssKb` | {'int': 3863} |
| `x11vncPssKb` | {'int': 3863} |
| `xfcePanelPssKb` | {'int': 3863} |
| `xfwm4PssKb` | {'int': 3863} |
| `xvfbPssKb` | {'int': 3863} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 816} |
| `kind` | {'str': 816} |
| `source` | {'str': 816} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3863 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
