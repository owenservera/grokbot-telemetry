# sandbox_telemetry_parse — 2027-01-02 09:10:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7518840 lines=10741
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4850 |
| `process_role_sample` | 4850 |
| `store_fuse_start` | 1029 |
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
| `chromeBrowserPssKb` | {'int': 4850} |
| `chromeGpuPssKb` | {'int': 4850} |
| `chromeOtherPssKb` | {'int': 4850} |
| `chromeProcesses` | {'int': 4850} |
| `chromeProfiles` | {'int': 4850} |
| `chromeRendererMaxPssKb` | {'int': 4850} |
| `chromeRendererPssKb` | {'int': 4850} |
| `chromeRenderers` | {'int': 4850} |
| `chromeTabs` | {'int': 4850} |
| `chromeTabsProbedProfiles` | {'int': 4850} |
| `chromeUtilityPssKb` | {'int': 4850} |
| `desktopPssKb` | {'int': 4850} |
| `hostPssKb` | {'int': 4850} |
| `initMode` | {'str': 4850} |
| `kind` | {'str': 4850} |
| `memAvailableKb` | {'int': 4850} |
| `memTotalKb` | {'int': 4850} |
| `memoryTuning` | {'bool': 4850} |
| `otherPssKb` | {'int': 4850} |
| `processes` | {'int': 4850} |
| `pssFallbackProcesses` | {'int': 4850} |
| `pssShmemKb` | {'int': 4850} |
| `shmemKb` | {'int': 4850} |
| `systemdProcesses` | {'int': 4850} |
| `systemdPssKb` | {'int': 4850} |
| `tmpfsDevShmKb` | {'int': 4850} |
| `tmpfsOtherKb` | {'int': 4850} |
| `tmpfsRunKb` | {'int': 4850} |
| `tmpfsRunUserKb` | {'int': 4850} |
| `tmpfsTailnetKb` | {'int': 4850} |
| `tmpfsTotalUsedKb` | {'int': 4850} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4850} |
| `boundedLogPssKb` | {'int': 4850} |
| `boxNodeOtherPssKb` | {'int': 4850} |
| `boxSystemPssKb` | {'int': 4850} |
| `cookiePersistPssKb` | {'int': 4850} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4850} |
| `desktopOtherPssKb` | {'int': 4850} |
| `egressTunnelPssKb` | {'int': 4850} |
| `execDaemonPrimaryPssKb` | {'int': 4850} |
| `execDaemonWindowProcesses` | {'int': 4850} |
| `execDaemonWindowPssKb` | {'int': 4850} |
| `exitWatchPssKb` | {'int': 4850} |
| `kind` | {'str': 4850} |
| `memoryTuning` | {'bool': 4850} |
| `memoryWatchPssKb` | {'int': 4850} |
| `picomPssKb` | {'int': 4850} |
| `playwrightServerPssKb` | {'int': 4850} |
| `playwrightWorkerPssKb` | {'int': 4850} |
| `sandHostPssKb` | {'int': 4850} |
| `sessionSyncPssKb` | {'int': 4850} |
| `storeFusePssKb` | {'int': 4850} |
| `supervisorPssKb` | {'int': 4850} |
| `systemdJournaldPssKb` | {'int': 4850} |
| `systemdOtherPssKb` | {'int': 4850} |
| `trustAnchorsPssKb` | {'int': 4850} |
| `uaGovernorPssKb` | {'int': 4850} |
| `unrecognizedNodeProcesses` | {'int': 4850} |
| `unrecognizedNodePssKb` | {'int': 4850} |
| `unrecognizedOtherPssKb` | {'int': 4850} |
| `webBotAuthPssKb` | {'int': 4850} |
| `websockifyPssKb` | {'int': 4850} |
| `windowRouterPssKb` | {'int': 4850} |
| `x11vncPssKb` | {'int': 4850} |
| `xfcePanelPssKb` | {'int': 4850} |
| `xfwm4PssKb` | {'int': 4850} |
| `xvfbPssKb` | {'int': 4850} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1029} |
| `kind` | {'str': 1029} |
| `source` | {'str': 1029} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4850 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
