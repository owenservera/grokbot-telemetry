# sandbox_telemetry_parse — 2027-01-02 02:44:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7106441 lines=10152
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4584 |
| `process_role_sample` | 4584 |
| `store_fuse_start` | 972 |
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
| `chromeBrowserPssKb` | {'int': 4584} |
| `chromeGpuPssKb` | {'int': 4584} |
| `chromeOtherPssKb` | {'int': 4584} |
| `chromeProcesses` | {'int': 4584} |
| `chromeProfiles` | {'int': 4584} |
| `chromeRendererMaxPssKb` | {'int': 4584} |
| `chromeRendererPssKb` | {'int': 4584} |
| `chromeRenderers` | {'int': 4584} |
| `chromeTabs` | {'int': 4584} |
| `chromeTabsProbedProfiles` | {'int': 4584} |
| `chromeUtilityPssKb` | {'int': 4584} |
| `desktopPssKb` | {'int': 4584} |
| `hostPssKb` | {'int': 4584} |
| `initMode` | {'str': 4584} |
| `kind` | {'str': 4584} |
| `memAvailableKb` | {'int': 4584} |
| `memTotalKb` | {'int': 4584} |
| `memoryTuning` | {'bool': 4584} |
| `otherPssKb` | {'int': 4584} |
| `processes` | {'int': 4584} |
| `pssFallbackProcesses` | {'int': 4584} |
| `pssShmemKb` | {'int': 4584} |
| `shmemKb` | {'int': 4584} |
| `systemdProcesses` | {'int': 4584} |
| `systemdPssKb` | {'int': 4584} |
| `tmpfsDevShmKb` | {'int': 4584} |
| `tmpfsOtherKb` | {'int': 4584} |
| `tmpfsRunKb` | {'int': 4584} |
| `tmpfsRunUserKb` | {'int': 4584} |
| `tmpfsTailnetKb` | {'int': 4584} |
| `tmpfsTotalUsedKb` | {'int': 4584} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4584} |
| `boundedLogPssKb` | {'int': 4584} |
| `boxNodeOtherPssKb` | {'int': 4584} |
| `boxSystemPssKb` | {'int': 4584} |
| `cookiePersistPssKb` | {'int': 4584} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4584} |
| `desktopOtherPssKb` | {'int': 4584} |
| `egressTunnelPssKb` | {'int': 4584} |
| `execDaemonPrimaryPssKb` | {'int': 4584} |
| `execDaemonWindowProcesses` | {'int': 4584} |
| `execDaemonWindowPssKb` | {'int': 4584} |
| `exitWatchPssKb` | {'int': 4584} |
| `kind` | {'str': 4584} |
| `memoryTuning` | {'bool': 4584} |
| `memoryWatchPssKb` | {'int': 4584} |
| `picomPssKb` | {'int': 4584} |
| `playwrightServerPssKb` | {'int': 4584} |
| `playwrightWorkerPssKb` | {'int': 4584} |
| `sandHostPssKb` | {'int': 4584} |
| `sessionSyncPssKb` | {'int': 4584} |
| `storeFusePssKb` | {'int': 4584} |
| `supervisorPssKb` | {'int': 4584} |
| `systemdJournaldPssKb` | {'int': 4584} |
| `systemdOtherPssKb` | {'int': 4584} |
| `trustAnchorsPssKb` | {'int': 4584} |
| `uaGovernorPssKb` | {'int': 4584} |
| `unrecognizedNodeProcesses` | {'int': 4584} |
| `unrecognizedNodePssKb` | {'int': 4584} |
| `unrecognizedOtherPssKb` | {'int': 4584} |
| `webBotAuthPssKb` | {'int': 4584} |
| `websockifyPssKb` | {'int': 4584} |
| `windowRouterPssKb` | {'int': 4584} |
| `x11vncPssKb` | {'int': 4584} |
| `xfcePanelPssKb` | {'int': 4584} |
| `xfwm4PssKb` | {'int': 4584} |
| `xvfbPssKb` | {'int': 4584} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 972} |
| `kind` | {'str': 972} |
| `source` | {'str': 972} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4584 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
