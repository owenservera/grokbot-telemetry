# sandbox_telemetry_parse — 2027-01-01 13:23:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6232384 lines=8907
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4020 |
| `process_role_sample` | 4020 |
| `store_fuse_start` | 855 |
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
| `chromeBrowserPssKb` | {'int': 4020} |
| `chromeGpuPssKb` | {'int': 4020} |
| `chromeOtherPssKb` | {'int': 4020} |
| `chromeProcesses` | {'int': 4020} |
| `chromeProfiles` | {'int': 4020} |
| `chromeRendererMaxPssKb` | {'int': 4020} |
| `chromeRendererPssKb` | {'int': 4020} |
| `chromeRenderers` | {'int': 4020} |
| `chromeTabs` | {'int': 4020} |
| `chromeTabsProbedProfiles` | {'int': 4020} |
| `chromeUtilityPssKb` | {'int': 4020} |
| `desktopPssKb` | {'int': 4020} |
| `hostPssKb` | {'int': 4020} |
| `initMode` | {'str': 4020} |
| `kind` | {'str': 4020} |
| `memAvailableKb` | {'int': 4020} |
| `memTotalKb` | {'int': 4020} |
| `memoryTuning` | {'bool': 4020} |
| `otherPssKb` | {'int': 4020} |
| `processes` | {'int': 4020} |
| `pssFallbackProcesses` | {'int': 4020} |
| `pssShmemKb` | {'int': 4020} |
| `shmemKb` | {'int': 4020} |
| `systemdProcesses` | {'int': 4020} |
| `systemdPssKb` | {'int': 4020} |
| `tmpfsDevShmKb` | {'int': 4020} |
| `tmpfsOtherKb` | {'int': 4020} |
| `tmpfsRunKb` | {'int': 4020} |
| `tmpfsRunUserKb` | {'int': 4020} |
| `tmpfsTailnetKb` | {'int': 4020} |
| `tmpfsTotalUsedKb` | {'int': 4020} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4020} |
| `boundedLogPssKb` | {'int': 4020} |
| `boxNodeOtherPssKb` | {'int': 4020} |
| `boxSystemPssKb` | {'int': 4020} |
| `cookiePersistPssKb` | {'int': 4020} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4020} |
| `desktopOtherPssKb` | {'int': 4020} |
| `egressTunnelPssKb` | {'int': 4020} |
| `execDaemonPrimaryPssKb` | {'int': 4020} |
| `execDaemonWindowProcesses` | {'int': 4020} |
| `execDaemonWindowPssKb` | {'int': 4020} |
| `exitWatchPssKb` | {'int': 4020} |
| `kind` | {'str': 4020} |
| `memoryTuning` | {'bool': 4020} |
| `memoryWatchPssKb` | {'int': 4020} |
| `picomPssKb` | {'int': 4020} |
| `playwrightServerPssKb` | {'int': 4020} |
| `playwrightWorkerPssKb` | {'int': 4020} |
| `sandHostPssKb` | {'int': 4020} |
| `sessionSyncPssKb` | {'int': 4020} |
| `storeFusePssKb` | {'int': 4020} |
| `supervisorPssKb` | {'int': 4020} |
| `systemdJournaldPssKb` | {'int': 4020} |
| `systemdOtherPssKb` | {'int': 4020} |
| `trustAnchorsPssKb` | {'int': 4020} |
| `uaGovernorPssKb` | {'int': 4020} |
| `unrecognizedNodeProcesses` | {'int': 4020} |
| `unrecognizedNodePssKb` | {'int': 4020} |
| `unrecognizedOtherPssKb` | {'int': 4020} |
| `webBotAuthPssKb` | {'int': 4020} |
| `websockifyPssKb` | {'int': 4020} |
| `windowRouterPssKb` | {'int': 4020} |
| `x11vncPssKb` | {'int': 4020} |
| `xfcePanelPssKb` | {'int': 4020} |
| `xfwm4PssKb` | {'int': 4020} |
| `xvfbPssKb` | {'int': 4020} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 855} |
| `kind` | {'str': 855} |
| `source` | {'str': 855} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4020 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
