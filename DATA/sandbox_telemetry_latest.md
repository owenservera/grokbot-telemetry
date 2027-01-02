# sandbox_telemetry_parse — 2027-01-02 16:02:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7963980 lines=11377
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5137 |
| `process_role_sample` | 5137 |
| `store_fuse_start` | 1091 |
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
| `chromeBrowserPssKb` | {'int': 5137} |
| `chromeGpuPssKb` | {'int': 5137} |
| `chromeOtherPssKb` | {'int': 5137} |
| `chromeProcesses` | {'int': 5137} |
| `chromeProfiles` | {'int': 5137} |
| `chromeRendererMaxPssKb` | {'int': 5137} |
| `chromeRendererPssKb` | {'int': 5137} |
| `chromeRenderers` | {'int': 5137} |
| `chromeTabs` | {'int': 5137} |
| `chromeTabsProbedProfiles` | {'int': 5137} |
| `chromeUtilityPssKb` | {'int': 5137} |
| `desktopPssKb` | {'int': 5137} |
| `hostPssKb` | {'int': 5137} |
| `initMode` | {'str': 5137} |
| `kind` | {'str': 5137} |
| `memAvailableKb` | {'int': 5137} |
| `memTotalKb` | {'int': 5137} |
| `memoryTuning` | {'bool': 5137} |
| `otherPssKb` | {'int': 5137} |
| `processes` | {'int': 5137} |
| `pssFallbackProcesses` | {'int': 5137} |
| `pssShmemKb` | {'int': 5137} |
| `shmemKb` | {'int': 5137} |
| `systemdProcesses` | {'int': 5137} |
| `systemdPssKb` | {'int': 5137} |
| `tmpfsDevShmKb` | {'int': 5137} |
| `tmpfsOtherKb` | {'int': 5137} |
| `tmpfsRunKb` | {'int': 5137} |
| `tmpfsRunUserKb` | {'int': 5137} |
| `tmpfsTailnetKb` | {'int': 5137} |
| `tmpfsTotalUsedKb` | {'int': 5137} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5137} |
| `boundedLogPssKb` | {'int': 5137} |
| `boxNodeOtherPssKb` | {'int': 5137} |
| `boxSystemPssKb` | {'int': 5137} |
| `cookiePersistPssKb` | {'int': 5137} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5137} |
| `desktopOtherPssKb` | {'int': 5137} |
| `egressTunnelPssKb` | {'int': 5137} |
| `execDaemonPrimaryPssKb` | {'int': 5137} |
| `execDaemonWindowProcesses` | {'int': 5137} |
| `execDaemonWindowPssKb` | {'int': 5137} |
| `exitWatchPssKb` | {'int': 5137} |
| `kind` | {'str': 5137} |
| `memoryTuning` | {'bool': 5137} |
| `memoryWatchPssKb` | {'int': 5137} |
| `picomPssKb` | {'int': 5137} |
| `playwrightServerPssKb` | {'int': 5137} |
| `playwrightWorkerPssKb` | {'int': 5137} |
| `sandHostPssKb` | {'int': 5137} |
| `sessionSyncPssKb` | {'int': 5137} |
| `storeFusePssKb` | {'int': 5137} |
| `supervisorPssKb` | {'int': 5137} |
| `systemdJournaldPssKb` | {'int': 5137} |
| `systemdOtherPssKb` | {'int': 5137} |
| `trustAnchorsPssKb` | {'int': 5137} |
| `uaGovernorPssKb` | {'int': 5137} |
| `unrecognizedNodeProcesses` | {'int': 5137} |
| `unrecognizedNodePssKb` | {'int': 5137} |
| `unrecognizedOtherPssKb` | {'int': 5137} |
| `webBotAuthPssKb` | {'int': 5137} |
| `websockifyPssKb` | {'int': 5137} |
| `windowRouterPssKb` | {'int': 5137} |
| `x11vncPssKb` | {'int': 5137} |
| `xfcePanelPssKb` | {'int': 5137} |
| `xfwm4PssKb` | {'int': 5137} |
| `xvfbPssKb` | {'int': 5137} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1091} |
| `kind` | {'str': 1091} |
| `source` | {'str': 1091} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5137 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
