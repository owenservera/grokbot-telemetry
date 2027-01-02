# sandbox_telemetry_parse — 2027-01-02 09:54:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7565481 lines=10809
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4880 |
| `process_role_sample` | 4880 |
| `store_fuse_start` | 1037 |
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
| `chromeBrowserPssKb` | {'int': 4880} |
| `chromeGpuPssKb` | {'int': 4880} |
| `chromeOtherPssKb` | {'int': 4880} |
| `chromeProcesses` | {'int': 4880} |
| `chromeProfiles` | {'int': 4880} |
| `chromeRendererMaxPssKb` | {'int': 4880} |
| `chromeRendererPssKb` | {'int': 4880} |
| `chromeRenderers` | {'int': 4880} |
| `chromeTabs` | {'int': 4880} |
| `chromeTabsProbedProfiles` | {'int': 4880} |
| `chromeUtilityPssKb` | {'int': 4880} |
| `desktopPssKb` | {'int': 4880} |
| `hostPssKb` | {'int': 4880} |
| `initMode` | {'str': 4880} |
| `kind` | {'str': 4880} |
| `memAvailableKb` | {'int': 4880} |
| `memTotalKb` | {'int': 4880} |
| `memoryTuning` | {'bool': 4880} |
| `otherPssKb` | {'int': 4880} |
| `processes` | {'int': 4880} |
| `pssFallbackProcesses` | {'int': 4880} |
| `pssShmemKb` | {'int': 4880} |
| `shmemKb` | {'int': 4880} |
| `systemdProcesses` | {'int': 4880} |
| `systemdPssKb` | {'int': 4880} |
| `tmpfsDevShmKb` | {'int': 4880} |
| `tmpfsOtherKb` | {'int': 4880} |
| `tmpfsRunKb` | {'int': 4880} |
| `tmpfsRunUserKb` | {'int': 4880} |
| `tmpfsTailnetKb` | {'int': 4880} |
| `tmpfsTotalUsedKb` | {'int': 4880} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4880} |
| `boundedLogPssKb` | {'int': 4880} |
| `boxNodeOtherPssKb` | {'int': 4880} |
| `boxSystemPssKb` | {'int': 4880} |
| `cookiePersistPssKb` | {'int': 4880} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4880} |
| `desktopOtherPssKb` | {'int': 4880} |
| `egressTunnelPssKb` | {'int': 4880} |
| `execDaemonPrimaryPssKb` | {'int': 4880} |
| `execDaemonWindowProcesses` | {'int': 4880} |
| `execDaemonWindowPssKb` | {'int': 4880} |
| `exitWatchPssKb` | {'int': 4880} |
| `kind` | {'str': 4880} |
| `memoryTuning` | {'bool': 4880} |
| `memoryWatchPssKb` | {'int': 4880} |
| `picomPssKb` | {'int': 4880} |
| `playwrightServerPssKb` | {'int': 4880} |
| `playwrightWorkerPssKb` | {'int': 4880} |
| `sandHostPssKb` | {'int': 4880} |
| `sessionSyncPssKb` | {'int': 4880} |
| `storeFusePssKb` | {'int': 4880} |
| `supervisorPssKb` | {'int': 4880} |
| `systemdJournaldPssKb` | {'int': 4880} |
| `systemdOtherPssKb` | {'int': 4880} |
| `trustAnchorsPssKb` | {'int': 4880} |
| `uaGovernorPssKb` | {'int': 4880} |
| `unrecognizedNodeProcesses` | {'int': 4880} |
| `unrecognizedNodePssKb` | {'int': 4880} |
| `unrecognizedOtherPssKb` | {'int': 4880} |
| `webBotAuthPssKb` | {'int': 4880} |
| `websockifyPssKb` | {'int': 4880} |
| `windowRouterPssKb` | {'int': 4880} |
| `x11vncPssKb` | {'int': 4880} |
| `xfcePanelPssKb` | {'int': 4880} |
| `xfwm4PssKb` | {'int': 4880} |
| `xvfbPssKb` | {'int': 4880} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1037} |
| `kind` | {'str': 1037} |
| `source` | {'str': 1037} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4880 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
