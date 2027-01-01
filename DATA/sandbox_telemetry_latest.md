# sandbox_telemetry_parse — 2027-01-01 09:56:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6015094 lines=8593
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3880 |
| `process_role_sample` | 3880 |
| `store_fuse_start` | 821 |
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
| `chromeBrowserPssKb` | {'int': 3880} |
| `chromeGpuPssKb` | {'int': 3880} |
| `chromeOtherPssKb` | {'int': 3880} |
| `chromeProcesses` | {'int': 3880} |
| `chromeProfiles` | {'int': 3880} |
| `chromeRendererMaxPssKb` | {'int': 3880} |
| `chromeRendererPssKb` | {'int': 3880} |
| `chromeRenderers` | {'int': 3880} |
| `chromeTabs` | {'int': 3880} |
| `chromeTabsProbedProfiles` | {'int': 3880} |
| `chromeUtilityPssKb` | {'int': 3880} |
| `desktopPssKb` | {'int': 3880} |
| `hostPssKb` | {'int': 3880} |
| `initMode` | {'str': 3880} |
| `kind` | {'str': 3880} |
| `memAvailableKb` | {'int': 3880} |
| `memTotalKb` | {'int': 3880} |
| `memoryTuning` | {'bool': 3880} |
| `otherPssKb` | {'int': 3880} |
| `processes` | {'int': 3880} |
| `pssFallbackProcesses` | {'int': 3880} |
| `pssShmemKb` | {'int': 3880} |
| `shmemKb` | {'int': 3880} |
| `systemdProcesses` | {'int': 3880} |
| `systemdPssKb` | {'int': 3880} |
| `tmpfsDevShmKb` | {'int': 3880} |
| `tmpfsOtherKb` | {'int': 3880} |
| `tmpfsRunKb` | {'int': 3880} |
| `tmpfsRunUserKb` | {'int': 3880} |
| `tmpfsTailnetKb` | {'int': 3880} |
| `tmpfsTotalUsedKb` | {'int': 3880} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3880} |
| `boundedLogPssKb` | {'int': 3880} |
| `boxNodeOtherPssKb` | {'int': 3880} |
| `boxSystemPssKb` | {'int': 3880} |
| `cookiePersistPssKb` | {'int': 3880} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3880} |
| `desktopOtherPssKb` | {'int': 3880} |
| `egressTunnelPssKb` | {'int': 3880} |
| `execDaemonPrimaryPssKb` | {'int': 3880} |
| `execDaemonWindowProcesses` | {'int': 3880} |
| `execDaemonWindowPssKb` | {'int': 3880} |
| `exitWatchPssKb` | {'int': 3880} |
| `kind` | {'str': 3880} |
| `memoryTuning` | {'bool': 3880} |
| `memoryWatchPssKb` | {'int': 3880} |
| `picomPssKb` | {'int': 3880} |
| `playwrightServerPssKb` | {'int': 3880} |
| `playwrightWorkerPssKb` | {'int': 3880} |
| `sandHostPssKb` | {'int': 3880} |
| `sessionSyncPssKb` | {'int': 3880} |
| `storeFusePssKb` | {'int': 3880} |
| `supervisorPssKb` | {'int': 3880} |
| `systemdJournaldPssKb` | {'int': 3880} |
| `systemdOtherPssKb` | {'int': 3880} |
| `trustAnchorsPssKb` | {'int': 3880} |
| `uaGovernorPssKb` | {'int': 3880} |
| `unrecognizedNodeProcesses` | {'int': 3880} |
| `unrecognizedNodePssKb` | {'int': 3880} |
| `unrecognizedOtherPssKb` | {'int': 3880} |
| `webBotAuthPssKb` | {'int': 3880} |
| `websockifyPssKb` | {'int': 3880} |
| `windowRouterPssKb` | {'int': 3880} |
| `x11vncPssKb` | {'int': 3880} |
| `xfcePanelPssKb` | {'int': 3880} |
| `xfwm4PssKb` | {'int': 3880} |
| `xvfbPssKb` | {'int': 3880} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 821} |
| `kind` | {'str': 821} |
| `source` | {'str': 821} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3880 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
