# sandbox_telemetry_parse — 2027-01-02 09:00:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7503436 lines=10720
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4840 |
| `process_role_sample` | 4840 |
| `store_fuse_start` | 1028 |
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
| `chromeBrowserPssKb` | {'int': 4840} |
| `chromeGpuPssKb` | {'int': 4840} |
| `chromeOtherPssKb` | {'int': 4840} |
| `chromeProcesses` | {'int': 4840} |
| `chromeProfiles` | {'int': 4840} |
| `chromeRendererMaxPssKb` | {'int': 4840} |
| `chromeRendererPssKb` | {'int': 4840} |
| `chromeRenderers` | {'int': 4840} |
| `chromeTabs` | {'int': 4840} |
| `chromeTabsProbedProfiles` | {'int': 4840} |
| `chromeUtilityPssKb` | {'int': 4840} |
| `desktopPssKb` | {'int': 4840} |
| `hostPssKb` | {'int': 4840} |
| `initMode` | {'str': 4840} |
| `kind` | {'str': 4840} |
| `memAvailableKb` | {'int': 4840} |
| `memTotalKb` | {'int': 4840} |
| `memoryTuning` | {'bool': 4840} |
| `otherPssKb` | {'int': 4840} |
| `processes` | {'int': 4840} |
| `pssFallbackProcesses` | {'int': 4840} |
| `pssShmemKb` | {'int': 4840} |
| `shmemKb` | {'int': 4840} |
| `systemdProcesses` | {'int': 4840} |
| `systemdPssKb` | {'int': 4840} |
| `tmpfsDevShmKb` | {'int': 4840} |
| `tmpfsOtherKb` | {'int': 4840} |
| `tmpfsRunKb` | {'int': 4840} |
| `tmpfsRunUserKb` | {'int': 4840} |
| `tmpfsTailnetKb` | {'int': 4840} |
| `tmpfsTotalUsedKb` | {'int': 4840} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4840} |
| `boundedLogPssKb` | {'int': 4840} |
| `boxNodeOtherPssKb` | {'int': 4840} |
| `boxSystemPssKb` | {'int': 4840} |
| `cookiePersistPssKb` | {'int': 4840} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4840} |
| `desktopOtherPssKb` | {'int': 4840} |
| `egressTunnelPssKb` | {'int': 4840} |
| `execDaemonPrimaryPssKb` | {'int': 4840} |
| `execDaemonWindowProcesses` | {'int': 4840} |
| `execDaemonWindowPssKb` | {'int': 4840} |
| `exitWatchPssKb` | {'int': 4840} |
| `kind` | {'str': 4840} |
| `memoryTuning` | {'bool': 4840} |
| `memoryWatchPssKb` | {'int': 4840} |
| `picomPssKb` | {'int': 4840} |
| `playwrightServerPssKb` | {'int': 4840} |
| `playwrightWorkerPssKb` | {'int': 4840} |
| `sandHostPssKb` | {'int': 4840} |
| `sessionSyncPssKb` | {'int': 4840} |
| `storeFusePssKb` | {'int': 4840} |
| `supervisorPssKb` | {'int': 4840} |
| `systemdJournaldPssKb` | {'int': 4840} |
| `systemdOtherPssKb` | {'int': 4840} |
| `trustAnchorsPssKb` | {'int': 4840} |
| `uaGovernorPssKb` | {'int': 4840} |
| `unrecognizedNodeProcesses` | {'int': 4840} |
| `unrecognizedNodePssKb` | {'int': 4840} |
| `unrecognizedOtherPssKb` | {'int': 4840} |
| `webBotAuthPssKb` | {'int': 4840} |
| `websockifyPssKb` | {'int': 4840} |
| `windowRouterPssKb` | {'int': 4840} |
| `x11vncPssKb` | {'int': 4840} |
| `xfcePanelPssKb` | {'int': 4840} |
| `xfwm4PssKb` | {'int': 4840} |
| `xvfbPssKb` | {'int': 4840} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1028} |
| `kind` | {'str': 1028} |
| `source` | {'str': 1028} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4840 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
