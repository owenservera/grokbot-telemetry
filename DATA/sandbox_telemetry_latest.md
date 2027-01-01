# sandbox_telemetry_parse — 2027-01-01 02:39:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5550885 lines=7922
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3581 |
| `process_role_sample` | 3581 |
| `store_fuse_start` | 748 |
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
| `chromeBrowserPssKb` | {'int': 3581} |
| `chromeGpuPssKb` | {'int': 3581} |
| `chromeOtherPssKb` | {'int': 3581} |
| `chromeProcesses` | {'int': 3581} |
| `chromeProfiles` | {'int': 3581} |
| `chromeRendererMaxPssKb` | {'int': 3581} |
| `chromeRendererPssKb` | {'int': 3581} |
| `chromeRenderers` | {'int': 3581} |
| `chromeTabs` | {'int': 3581} |
| `chromeTabsProbedProfiles` | {'int': 3581} |
| `chromeUtilityPssKb` | {'int': 3581} |
| `desktopPssKb` | {'int': 3581} |
| `hostPssKb` | {'int': 3581} |
| `initMode` | {'str': 3581} |
| `kind` | {'str': 3581} |
| `memAvailableKb` | {'int': 3581} |
| `memTotalKb` | {'int': 3581} |
| `memoryTuning` | {'bool': 3581} |
| `otherPssKb` | {'int': 3581} |
| `processes` | {'int': 3581} |
| `pssFallbackProcesses` | {'int': 3581} |
| `pssShmemKb` | {'int': 3581} |
| `shmemKb` | {'int': 3581} |
| `systemdProcesses` | {'int': 3581} |
| `systemdPssKb` | {'int': 3581} |
| `tmpfsDevShmKb` | {'int': 3581} |
| `tmpfsOtherKb` | {'int': 3581} |
| `tmpfsRunKb` | {'int': 3581} |
| `tmpfsRunUserKb` | {'int': 3581} |
| `tmpfsTailnetKb` | {'int': 3581} |
| `tmpfsTotalUsedKb` | {'int': 3581} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3581} |
| `boundedLogPssKb` | {'int': 3581} |
| `boxNodeOtherPssKb` | {'int': 3581} |
| `boxSystemPssKb` | {'int': 3581} |
| `cookiePersistPssKb` | {'int': 3581} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3581} |
| `desktopOtherPssKb` | {'int': 3581} |
| `egressTunnelPssKb` | {'int': 3581} |
| `execDaemonPrimaryPssKb` | {'int': 3581} |
| `execDaemonWindowProcesses` | {'int': 3581} |
| `execDaemonWindowPssKb` | {'int': 3581} |
| `exitWatchPssKb` | {'int': 3581} |
| `kind` | {'str': 3581} |
| `memoryTuning` | {'bool': 3581} |
| `memoryWatchPssKb` | {'int': 3581} |
| `picomPssKb` | {'int': 3581} |
| `playwrightServerPssKb` | {'int': 3581} |
| `playwrightWorkerPssKb` | {'int': 3581} |
| `sandHostPssKb` | {'int': 3581} |
| `sessionSyncPssKb` | {'int': 3581} |
| `storeFusePssKb` | {'int': 3581} |
| `supervisorPssKb` | {'int': 3581} |
| `systemdJournaldPssKb` | {'int': 3581} |
| `systemdOtherPssKb` | {'int': 3581} |
| `trustAnchorsPssKb` | {'int': 3581} |
| `uaGovernorPssKb` | {'int': 3581} |
| `unrecognizedNodeProcesses` | {'int': 3581} |
| `unrecognizedNodePssKb` | {'int': 3581} |
| `unrecognizedOtherPssKb` | {'int': 3581} |
| `webBotAuthPssKb` | {'int': 3581} |
| `websockifyPssKb` | {'int': 3581} |
| `windowRouterPssKb` | {'int': 3581} |
| `x11vncPssKb` | {'int': 3581} |
| `xfcePanelPssKb` | {'int': 3581} |
| `xfwm4PssKb` | {'int': 3581} |
| `xvfbPssKb` | {'int': 3581} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 748} |
| `kind` | {'str': 748} |
| `source` | {'str': 748} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3581 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
