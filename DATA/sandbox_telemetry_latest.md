# sandbox_telemetry_parse — 2027-01-01 18:56:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6590675 lines=9421
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4251 |
| `process_role_sample` | 4251 |
| `store_fuse_start` | 907 |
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
| `chromeBrowserPssKb` | {'int': 4251} |
| `chromeGpuPssKb` | {'int': 4251} |
| `chromeOtherPssKb` | {'int': 4251} |
| `chromeProcesses` | {'int': 4251} |
| `chromeProfiles` | {'int': 4251} |
| `chromeRendererMaxPssKb` | {'int': 4251} |
| `chromeRendererPssKb` | {'int': 4251} |
| `chromeRenderers` | {'int': 4251} |
| `chromeTabs` | {'int': 4251} |
| `chromeTabsProbedProfiles` | {'int': 4251} |
| `chromeUtilityPssKb` | {'int': 4251} |
| `desktopPssKb` | {'int': 4251} |
| `hostPssKb` | {'int': 4251} |
| `initMode` | {'str': 4251} |
| `kind` | {'str': 4251} |
| `memAvailableKb` | {'int': 4251} |
| `memTotalKb` | {'int': 4251} |
| `memoryTuning` | {'bool': 4251} |
| `otherPssKb` | {'int': 4251} |
| `processes` | {'int': 4251} |
| `pssFallbackProcesses` | {'int': 4251} |
| `pssShmemKb` | {'int': 4251} |
| `shmemKb` | {'int': 4251} |
| `systemdProcesses` | {'int': 4251} |
| `systemdPssKb` | {'int': 4251} |
| `tmpfsDevShmKb` | {'int': 4251} |
| `tmpfsOtherKb` | {'int': 4251} |
| `tmpfsRunKb` | {'int': 4251} |
| `tmpfsRunUserKb` | {'int': 4251} |
| `tmpfsTailnetKb` | {'int': 4251} |
| `tmpfsTotalUsedKb` | {'int': 4251} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4251} |
| `boundedLogPssKb` | {'int': 4251} |
| `boxNodeOtherPssKb` | {'int': 4251} |
| `boxSystemPssKb` | {'int': 4251} |
| `cookiePersistPssKb` | {'int': 4251} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4251} |
| `desktopOtherPssKb` | {'int': 4251} |
| `egressTunnelPssKb` | {'int': 4251} |
| `execDaemonPrimaryPssKb` | {'int': 4251} |
| `execDaemonWindowProcesses` | {'int': 4251} |
| `execDaemonWindowPssKb` | {'int': 4251} |
| `exitWatchPssKb` | {'int': 4251} |
| `kind` | {'str': 4251} |
| `memoryTuning` | {'bool': 4251} |
| `memoryWatchPssKb` | {'int': 4251} |
| `picomPssKb` | {'int': 4251} |
| `playwrightServerPssKb` | {'int': 4251} |
| `playwrightWorkerPssKb` | {'int': 4251} |
| `sandHostPssKb` | {'int': 4251} |
| `sessionSyncPssKb` | {'int': 4251} |
| `storeFusePssKb` | {'int': 4251} |
| `supervisorPssKb` | {'int': 4251} |
| `systemdJournaldPssKb` | {'int': 4251} |
| `systemdOtherPssKb` | {'int': 4251} |
| `trustAnchorsPssKb` | {'int': 4251} |
| `uaGovernorPssKb` | {'int': 4251} |
| `unrecognizedNodeProcesses` | {'int': 4251} |
| `unrecognizedNodePssKb` | {'int': 4251} |
| `unrecognizedOtherPssKb` | {'int': 4251} |
| `webBotAuthPssKb` | {'int': 4251} |
| `websockifyPssKb` | {'int': 4251} |
| `windowRouterPssKb` | {'int': 4251} |
| `x11vncPssKb` | {'int': 4251} |
| `xfcePanelPssKb` | {'int': 4251} |
| `xfwm4PssKb` | {'int': 4251} |
| `xvfbPssKb` | {'int': 4251} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 907} |
| `kind` | {'str': 907} |
| `source` | {'str': 907} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4251 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
