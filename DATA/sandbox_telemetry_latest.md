# sandbox_telemetry_parse — 2027-01-02 12:37:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7751489 lines=11074
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5000 |
| `process_role_sample` | 5000 |
| `store_fuse_start` | 1062 |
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
| `chromeBrowserPssKb` | {'int': 5000} |
| `chromeGpuPssKb` | {'int': 5000} |
| `chromeOtherPssKb` | {'int': 5000} |
| `chromeProcesses` | {'int': 5000} |
| `chromeProfiles` | {'int': 5000} |
| `chromeRendererMaxPssKb` | {'int': 5000} |
| `chromeRendererPssKb` | {'int': 5000} |
| `chromeRenderers` | {'int': 5000} |
| `chromeTabs` | {'int': 5000} |
| `chromeTabsProbedProfiles` | {'int': 5000} |
| `chromeUtilityPssKb` | {'int': 5000} |
| `desktopPssKb` | {'int': 5000} |
| `hostPssKb` | {'int': 5000} |
| `initMode` | {'str': 5000} |
| `kind` | {'str': 5000} |
| `memAvailableKb` | {'int': 5000} |
| `memTotalKb` | {'int': 5000} |
| `memoryTuning` | {'bool': 5000} |
| `otherPssKb` | {'int': 5000} |
| `processes` | {'int': 5000} |
| `pssFallbackProcesses` | {'int': 5000} |
| `pssShmemKb` | {'int': 5000} |
| `shmemKb` | {'int': 5000} |
| `systemdProcesses` | {'int': 5000} |
| `systemdPssKb` | {'int': 5000} |
| `tmpfsDevShmKb` | {'int': 5000} |
| `tmpfsOtherKb` | {'int': 5000} |
| `tmpfsRunKb` | {'int': 5000} |
| `tmpfsRunUserKb` | {'int': 5000} |
| `tmpfsTailnetKb` | {'int': 5000} |
| `tmpfsTotalUsedKb` | {'int': 5000} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5000} |
| `boundedLogPssKb` | {'int': 5000} |
| `boxNodeOtherPssKb` | {'int': 5000} |
| `boxSystemPssKb` | {'int': 5000} |
| `cookiePersistPssKb` | {'int': 5000} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5000} |
| `desktopOtherPssKb` | {'int': 5000} |
| `egressTunnelPssKb` | {'int': 5000} |
| `execDaemonPrimaryPssKb` | {'int': 5000} |
| `execDaemonWindowProcesses` | {'int': 5000} |
| `execDaemonWindowPssKb` | {'int': 5000} |
| `exitWatchPssKb` | {'int': 5000} |
| `kind` | {'str': 5000} |
| `memoryTuning` | {'bool': 5000} |
| `memoryWatchPssKb` | {'int': 5000} |
| `picomPssKb` | {'int': 5000} |
| `playwrightServerPssKb` | {'int': 5000} |
| `playwrightWorkerPssKb` | {'int': 5000} |
| `sandHostPssKb` | {'int': 5000} |
| `sessionSyncPssKb` | {'int': 5000} |
| `storeFusePssKb` | {'int': 5000} |
| `supervisorPssKb` | {'int': 5000} |
| `systemdJournaldPssKb` | {'int': 5000} |
| `systemdOtherPssKb` | {'int': 5000} |
| `trustAnchorsPssKb` | {'int': 5000} |
| `uaGovernorPssKb` | {'int': 5000} |
| `unrecognizedNodeProcesses` | {'int': 5000} |
| `unrecognizedNodePssKb` | {'int': 5000} |
| `unrecognizedOtherPssKb` | {'int': 5000} |
| `webBotAuthPssKb` | {'int': 5000} |
| `websockifyPssKb` | {'int': 5000} |
| `windowRouterPssKb` | {'int': 5000} |
| `x11vncPssKb` | {'int': 5000} |
| `xfcePanelPssKb` | {'int': 5000} |
| `xfwm4PssKb` | {'int': 5000} |
| `xvfbPssKb` | {'int': 5000} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1062} |
| `kind` | {'str': 1062} |
| `source` | {'str': 1062} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5000 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
