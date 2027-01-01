# sandbox_telemetry_parse — 2027-01-01 06:20:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5789915 lines=8267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3735 |
| `process_role_sample` | 3735 |
| `store_fuse_start` | 785 |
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
| `chromeBrowserPssKb` | {'int': 3735} |
| `chromeGpuPssKb` | {'int': 3735} |
| `chromeOtherPssKb` | {'int': 3735} |
| `chromeProcesses` | {'int': 3735} |
| `chromeProfiles` | {'int': 3735} |
| `chromeRendererMaxPssKb` | {'int': 3735} |
| `chromeRendererPssKb` | {'int': 3735} |
| `chromeRenderers` | {'int': 3735} |
| `chromeTabs` | {'int': 3735} |
| `chromeTabsProbedProfiles` | {'int': 3735} |
| `chromeUtilityPssKb` | {'int': 3735} |
| `desktopPssKb` | {'int': 3735} |
| `hostPssKb` | {'int': 3735} |
| `initMode` | {'str': 3735} |
| `kind` | {'str': 3735} |
| `memAvailableKb` | {'int': 3735} |
| `memTotalKb` | {'int': 3735} |
| `memoryTuning` | {'bool': 3735} |
| `otherPssKb` | {'int': 3735} |
| `processes` | {'int': 3735} |
| `pssFallbackProcesses` | {'int': 3735} |
| `pssShmemKb` | {'int': 3735} |
| `shmemKb` | {'int': 3735} |
| `systemdProcesses` | {'int': 3735} |
| `systemdPssKb` | {'int': 3735} |
| `tmpfsDevShmKb` | {'int': 3735} |
| `tmpfsOtherKb` | {'int': 3735} |
| `tmpfsRunKb` | {'int': 3735} |
| `tmpfsRunUserKb` | {'int': 3735} |
| `tmpfsTailnetKb` | {'int': 3735} |
| `tmpfsTotalUsedKb` | {'int': 3735} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3735} |
| `boundedLogPssKb` | {'int': 3735} |
| `boxNodeOtherPssKb` | {'int': 3735} |
| `boxSystemPssKb` | {'int': 3735} |
| `cookiePersistPssKb` | {'int': 3735} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3735} |
| `desktopOtherPssKb` | {'int': 3735} |
| `egressTunnelPssKb` | {'int': 3735} |
| `execDaemonPrimaryPssKb` | {'int': 3735} |
| `execDaemonWindowProcesses` | {'int': 3735} |
| `execDaemonWindowPssKb` | {'int': 3735} |
| `exitWatchPssKb` | {'int': 3735} |
| `kind` | {'str': 3735} |
| `memoryTuning` | {'bool': 3735} |
| `memoryWatchPssKb` | {'int': 3735} |
| `picomPssKb` | {'int': 3735} |
| `playwrightServerPssKb` | {'int': 3735} |
| `playwrightWorkerPssKb` | {'int': 3735} |
| `sandHostPssKb` | {'int': 3735} |
| `sessionSyncPssKb` | {'int': 3735} |
| `storeFusePssKb` | {'int': 3735} |
| `supervisorPssKb` | {'int': 3735} |
| `systemdJournaldPssKb` | {'int': 3735} |
| `systemdOtherPssKb` | {'int': 3735} |
| `trustAnchorsPssKb` | {'int': 3735} |
| `uaGovernorPssKb` | {'int': 3735} |
| `unrecognizedNodeProcesses` | {'int': 3735} |
| `unrecognizedNodePssKb` | {'int': 3735} |
| `unrecognizedOtherPssKb` | {'int': 3735} |
| `webBotAuthPssKb` | {'int': 3735} |
| `websockifyPssKb` | {'int': 3735} |
| `windowRouterPssKb` | {'int': 3735} |
| `x11vncPssKb` | {'int': 3735} |
| `xfcePanelPssKb` | {'int': 3735} |
| `xfwm4PssKb` | {'int': 3735} |
| `xvfbPssKb` | {'int': 3735} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 785} |
| `kind` | {'str': 785} |
| `source` | {'str': 785} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3735 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
