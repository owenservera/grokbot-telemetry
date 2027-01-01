# sandbox_telemetry_parse — 2027-01-01 13:12:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6221492 lines=8891
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4013 |
| `process_role_sample` | 4013 |
| `store_fuse_start` | 853 |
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
| `chromeBrowserPssKb` | {'int': 4013} |
| `chromeGpuPssKb` | {'int': 4013} |
| `chromeOtherPssKb` | {'int': 4013} |
| `chromeProcesses` | {'int': 4013} |
| `chromeProfiles` | {'int': 4013} |
| `chromeRendererMaxPssKb` | {'int': 4013} |
| `chromeRendererPssKb` | {'int': 4013} |
| `chromeRenderers` | {'int': 4013} |
| `chromeTabs` | {'int': 4013} |
| `chromeTabsProbedProfiles` | {'int': 4013} |
| `chromeUtilityPssKb` | {'int': 4013} |
| `desktopPssKb` | {'int': 4013} |
| `hostPssKb` | {'int': 4013} |
| `initMode` | {'str': 4013} |
| `kind` | {'str': 4013} |
| `memAvailableKb` | {'int': 4013} |
| `memTotalKb` | {'int': 4013} |
| `memoryTuning` | {'bool': 4013} |
| `otherPssKb` | {'int': 4013} |
| `processes` | {'int': 4013} |
| `pssFallbackProcesses` | {'int': 4013} |
| `pssShmemKb` | {'int': 4013} |
| `shmemKb` | {'int': 4013} |
| `systemdProcesses` | {'int': 4013} |
| `systemdPssKb` | {'int': 4013} |
| `tmpfsDevShmKb` | {'int': 4013} |
| `tmpfsOtherKb` | {'int': 4013} |
| `tmpfsRunKb` | {'int': 4013} |
| `tmpfsRunUserKb` | {'int': 4013} |
| `tmpfsTailnetKb` | {'int': 4013} |
| `tmpfsTotalUsedKb` | {'int': 4013} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4013} |
| `boundedLogPssKb` | {'int': 4013} |
| `boxNodeOtherPssKb` | {'int': 4013} |
| `boxSystemPssKb` | {'int': 4013} |
| `cookiePersistPssKb` | {'int': 4013} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4013} |
| `desktopOtherPssKb` | {'int': 4013} |
| `egressTunnelPssKb` | {'int': 4013} |
| `execDaemonPrimaryPssKb` | {'int': 4013} |
| `execDaemonWindowProcesses` | {'int': 4013} |
| `execDaemonWindowPssKb` | {'int': 4013} |
| `exitWatchPssKb` | {'int': 4013} |
| `kind` | {'str': 4013} |
| `memoryTuning` | {'bool': 4013} |
| `memoryWatchPssKb` | {'int': 4013} |
| `picomPssKb` | {'int': 4013} |
| `playwrightServerPssKb` | {'int': 4013} |
| `playwrightWorkerPssKb` | {'int': 4013} |
| `sandHostPssKb` | {'int': 4013} |
| `sessionSyncPssKb` | {'int': 4013} |
| `storeFusePssKb` | {'int': 4013} |
| `supervisorPssKb` | {'int': 4013} |
| `systemdJournaldPssKb` | {'int': 4013} |
| `systemdOtherPssKb` | {'int': 4013} |
| `trustAnchorsPssKb` | {'int': 4013} |
| `uaGovernorPssKb` | {'int': 4013} |
| `unrecognizedNodeProcesses` | {'int': 4013} |
| `unrecognizedNodePssKb` | {'int': 4013} |
| `unrecognizedOtherPssKb` | {'int': 4013} |
| `webBotAuthPssKb` | {'int': 4013} |
| `websockifyPssKb` | {'int': 4013} |
| `windowRouterPssKb` | {'int': 4013} |
| `x11vncPssKb` | {'int': 4013} |
| `xfcePanelPssKb` | {'int': 4013} |
| `xfwm4PssKb` | {'int': 4013} |
| `xvfbPssKb` | {'int': 4013} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 853} |
| `kind` | {'str': 853} |
| `source` | {'str': 853} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4013 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
