# sandbox_telemetry_parse — 2027-01-02 05:44:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7294213 lines=10422
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4705 |
| `process_role_sample` | 4705 |
| `store_fuse_start` | 1000 |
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
| `chromeBrowserPssKb` | {'int': 4705} |
| `chromeGpuPssKb` | {'int': 4705} |
| `chromeOtherPssKb` | {'int': 4705} |
| `chromeProcesses` | {'int': 4705} |
| `chromeProfiles` | {'int': 4705} |
| `chromeRendererMaxPssKb` | {'int': 4705} |
| `chromeRendererPssKb` | {'int': 4705} |
| `chromeRenderers` | {'int': 4705} |
| `chromeTabs` | {'int': 4705} |
| `chromeTabsProbedProfiles` | {'int': 4705} |
| `chromeUtilityPssKb` | {'int': 4705} |
| `desktopPssKb` | {'int': 4705} |
| `hostPssKb` | {'int': 4705} |
| `initMode` | {'str': 4705} |
| `kind` | {'str': 4705} |
| `memAvailableKb` | {'int': 4705} |
| `memTotalKb` | {'int': 4705} |
| `memoryTuning` | {'bool': 4705} |
| `otherPssKb` | {'int': 4705} |
| `processes` | {'int': 4705} |
| `pssFallbackProcesses` | {'int': 4705} |
| `pssShmemKb` | {'int': 4705} |
| `shmemKb` | {'int': 4705} |
| `systemdProcesses` | {'int': 4705} |
| `systemdPssKb` | {'int': 4705} |
| `tmpfsDevShmKb` | {'int': 4705} |
| `tmpfsOtherKb` | {'int': 4705} |
| `tmpfsRunKb` | {'int': 4705} |
| `tmpfsRunUserKb` | {'int': 4705} |
| `tmpfsTailnetKb` | {'int': 4705} |
| `tmpfsTotalUsedKb` | {'int': 4705} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4705} |
| `boundedLogPssKb` | {'int': 4705} |
| `boxNodeOtherPssKb` | {'int': 4705} |
| `boxSystemPssKb` | {'int': 4705} |
| `cookiePersistPssKb` | {'int': 4705} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4705} |
| `desktopOtherPssKb` | {'int': 4705} |
| `egressTunnelPssKb` | {'int': 4705} |
| `execDaemonPrimaryPssKb` | {'int': 4705} |
| `execDaemonWindowProcesses` | {'int': 4705} |
| `execDaemonWindowPssKb` | {'int': 4705} |
| `exitWatchPssKb` | {'int': 4705} |
| `kind` | {'str': 4705} |
| `memoryTuning` | {'bool': 4705} |
| `memoryWatchPssKb` | {'int': 4705} |
| `picomPssKb` | {'int': 4705} |
| `playwrightServerPssKb` | {'int': 4705} |
| `playwrightWorkerPssKb` | {'int': 4705} |
| `sandHostPssKb` | {'int': 4705} |
| `sessionSyncPssKb` | {'int': 4705} |
| `storeFusePssKb` | {'int': 4705} |
| `supervisorPssKb` | {'int': 4705} |
| `systemdJournaldPssKb` | {'int': 4705} |
| `systemdOtherPssKb` | {'int': 4705} |
| `trustAnchorsPssKb` | {'int': 4705} |
| `uaGovernorPssKb` | {'int': 4705} |
| `unrecognizedNodeProcesses` | {'int': 4705} |
| `unrecognizedNodePssKb` | {'int': 4705} |
| `unrecognizedOtherPssKb` | {'int': 4705} |
| `webBotAuthPssKb` | {'int': 4705} |
| `websockifyPssKb` | {'int': 4705} |
| `windowRouterPssKb` | {'int': 4705} |
| `x11vncPssKb` | {'int': 4705} |
| `xfcePanelPssKb` | {'int': 4705} |
| `xfwm4PssKb` | {'int': 4705} |
| `xvfbPssKb` | {'int': 4705} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1000} |
| `kind` | {'str': 1000} |
| `source` | {'str': 1000} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4705 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
