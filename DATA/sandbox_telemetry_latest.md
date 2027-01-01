# sandbox_telemetry_parse — 2027-01-01 07:04:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5839544 lines=8338
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3767 |
| `process_role_sample` | 3767 |
| `store_fuse_start` | 792 |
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
| `chromeBrowserPssKb` | {'int': 3767} |
| `chromeGpuPssKb` | {'int': 3767} |
| `chromeOtherPssKb` | {'int': 3767} |
| `chromeProcesses` | {'int': 3767} |
| `chromeProfiles` | {'int': 3767} |
| `chromeRendererMaxPssKb` | {'int': 3767} |
| `chromeRendererPssKb` | {'int': 3767} |
| `chromeRenderers` | {'int': 3767} |
| `chromeTabs` | {'int': 3767} |
| `chromeTabsProbedProfiles` | {'int': 3767} |
| `chromeUtilityPssKb` | {'int': 3767} |
| `desktopPssKb` | {'int': 3767} |
| `hostPssKb` | {'int': 3767} |
| `initMode` | {'str': 3767} |
| `kind` | {'str': 3767} |
| `memAvailableKb` | {'int': 3767} |
| `memTotalKb` | {'int': 3767} |
| `memoryTuning` | {'bool': 3767} |
| `otherPssKb` | {'int': 3767} |
| `processes` | {'int': 3767} |
| `pssFallbackProcesses` | {'int': 3767} |
| `pssShmemKb` | {'int': 3767} |
| `shmemKb` | {'int': 3767} |
| `systemdProcesses` | {'int': 3767} |
| `systemdPssKb` | {'int': 3767} |
| `tmpfsDevShmKb` | {'int': 3767} |
| `tmpfsOtherKb` | {'int': 3767} |
| `tmpfsRunKb` | {'int': 3767} |
| `tmpfsRunUserKb` | {'int': 3767} |
| `tmpfsTailnetKb` | {'int': 3767} |
| `tmpfsTotalUsedKb` | {'int': 3767} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3767} |
| `boundedLogPssKb` | {'int': 3767} |
| `boxNodeOtherPssKb` | {'int': 3767} |
| `boxSystemPssKb` | {'int': 3767} |
| `cookiePersistPssKb` | {'int': 3767} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3767} |
| `desktopOtherPssKb` | {'int': 3767} |
| `egressTunnelPssKb` | {'int': 3767} |
| `execDaemonPrimaryPssKb` | {'int': 3767} |
| `execDaemonWindowProcesses` | {'int': 3767} |
| `execDaemonWindowPssKb` | {'int': 3767} |
| `exitWatchPssKb` | {'int': 3767} |
| `kind` | {'str': 3767} |
| `memoryTuning` | {'bool': 3767} |
| `memoryWatchPssKb` | {'int': 3767} |
| `picomPssKb` | {'int': 3767} |
| `playwrightServerPssKb` | {'int': 3767} |
| `playwrightWorkerPssKb` | {'int': 3767} |
| `sandHostPssKb` | {'int': 3767} |
| `sessionSyncPssKb` | {'int': 3767} |
| `storeFusePssKb` | {'int': 3767} |
| `supervisorPssKb` | {'int': 3767} |
| `systemdJournaldPssKb` | {'int': 3767} |
| `systemdOtherPssKb` | {'int': 3767} |
| `trustAnchorsPssKb` | {'int': 3767} |
| `uaGovernorPssKb` | {'int': 3767} |
| `unrecognizedNodeProcesses` | {'int': 3767} |
| `unrecognizedNodePssKb` | {'int': 3767} |
| `unrecognizedOtherPssKb` | {'int': 3767} |
| `webBotAuthPssKb` | {'int': 3767} |
| `websockifyPssKb` | {'int': 3767} |
| `windowRouterPssKb` | {'int': 3767} |
| `x11vncPssKb` | {'int': 3767} |
| `xfcePanelPssKb` | {'int': 3767} |
| `xfwm4PssKb` | {'int': 3767} |
| `xvfbPssKb` | {'int': 3767} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 792} |
| `kind` | {'str': 792} |
| `source` | {'str': 792} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3767 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
