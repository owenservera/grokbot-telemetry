# sandbox_telemetry_parse — 2027-01-01 10:16:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6041380 lines=8630
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3897 |
| `process_role_sample` | 3897 |
| `store_fuse_start` | 824 |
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
| `chromeBrowserPssKb` | {'int': 3897} |
| `chromeGpuPssKb` | {'int': 3897} |
| `chromeOtherPssKb` | {'int': 3897} |
| `chromeProcesses` | {'int': 3897} |
| `chromeProfiles` | {'int': 3897} |
| `chromeRendererMaxPssKb` | {'int': 3897} |
| `chromeRendererPssKb` | {'int': 3897} |
| `chromeRenderers` | {'int': 3897} |
| `chromeTabs` | {'int': 3897} |
| `chromeTabsProbedProfiles` | {'int': 3897} |
| `chromeUtilityPssKb` | {'int': 3897} |
| `desktopPssKb` | {'int': 3897} |
| `hostPssKb` | {'int': 3897} |
| `initMode` | {'str': 3897} |
| `kind` | {'str': 3897} |
| `memAvailableKb` | {'int': 3897} |
| `memTotalKb` | {'int': 3897} |
| `memoryTuning` | {'bool': 3897} |
| `otherPssKb` | {'int': 3897} |
| `processes` | {'int': 3897} |
| `pssFallbackProcesses` | {'int': 3897} |
| `pssShmemKb` | {'int': 3897} |
| `shmemKb` | {'int': 3897} |
| `systemdProcesses` | {'int': 3897} |
| `systemdPssKb` | {'int': 3897} |
| `tmpfsDevShmKb` | {'int': 3897} |
| `tmpfsOtherKb` | {'int': 3897} |
| `tmpfsRunKb` | {'int': 3897} |
| `tmpfsRunUserKb` | {'int': 3897} |
| `tmpfsTailnetKb` | {'int': 3897} |
| `tmpfsTotalUsedKb` | {'int': 3897} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3897} |
| `boundedLogPssKb` | {'int': 3897} |
| `boxNodeOtherPssKb` | {'int': 3897} |
| `boxSystemPssKb` | {'int': 3897} |
| `cookiePersistPssKb` | {'int': 3897} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3897} |
| `desktopOtherPssKb` | {'int': 3897} |
| `egressTunnelPssKb` | {'int': 3897} |
| `execDaemonPrimaryPssKb` | {'int': 3897} |
| `execDaemonWindowProcesses` | {'int': 3897} |
| `execDaemonWindowPssKb` | {'int': 3897} |
| `exitWatchPssKb` | {'int': 3897} |
| `kind` | {'str': 3897} |
| `memoryTuning` | {'bool': 3897} |
| `memoryWatchPssKb` | {'int': 3897} |
| `picomPssKb` | {'int': 3897} |
| `playwrightServerPssKb` | {'int': 3897} |
| `playwrightWorkerPssKb` | {'int': 3897} |
| `sandHostPssKb` | {'int': 3897} |
| `sessionSyncPssKb` | {'int': 3897} |
| `storeFusePssKb` | {'int': 3897} |
| `supervisorPssKb` | {'int': 3897} |
| `systemdJournaldPssKb` | {'int': 3897} |
| `systemdOtherPssKb` | {'int': 3897} |
| `trustAnchorsPssKb` | {'int': 3897} |
| `uaGovernorPssKb` | {'int': 3897} |
| `unrecognizedNodeProcesses` | {'int': 3897} |
| `unrecognizedNodePssKb` | {'int': 3897} |
| `unrecognizedOtherPssKb` | {'int': 3897} |
| `webBotAuthPssKb` | {'int': 3897} |
| `websockifyPssKb` | {'int': 3897} |
| `windowRouterPssKb` | {'int': 3897} |
| `x11vncPssKb` | {'int': 3897} |
| `xfcePanelPssKb` | {'int': 3897} |
| `xfwm4PssKb` | {'int': 3897} |
| `xvfbPssKb` | {'int': 3897} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 824} |
| `kind` | {'str': 824} |
| `source` | {'str': 824} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3897 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
