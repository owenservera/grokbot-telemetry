# sandbox_telemetry_parse — 2027-01-02 06:26:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7340619 lines=10487
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4735 |
| `process_role_sample` | 4735 |
| `store_fuse_start` | 1005 |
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
| `chromeBrowserPssKb` | {'int': 4735} |
| `chromeGpuPssKb` | {'int': 4735} |
| `chromeOtherPssKb` | {'int': 4735} |
| `chromeProcesses` | {'int': 4735} |
| `chromeProfiles` | {'int': 4735} |
| `chromeRendererMaxPssKb` | {'int': 4735} |
| `chromeRendererPssKb` | {'int': 4735} |
| `chromeRenderers` | {'int': 4735} |
| `chromeTabs` | {'int': 4735} |
| `chromeTabsProbedProfiles` | {'int': 4735} |
| `chromeUtilityPssKb` | {'int': 4735} |
| `desktopPssKb` | {'int': 4735} |
| `hostPssKb` | {'int': 4735} |
| `initMode` | {'str': 4735} |
| `kind` | {'str': 4735} |
| `memAvailableKb` | {'int': 4735} |
| `memTotalKb` | {'int': 4735} |
| `memoryTuning` | {'bool': 4735} |
| `otherPssKb` | {'int': 4735} |
| `processes` | {'int': 4735} |
| `pssFallbackProcesses` | {'int': 4735} |
| `pssShmemKb` | {'int': 4735} |
| `shmemKb` | {'int': 4735} |
| `systemdProcesses` | {'int': 4735} |
| `systemdPssKb` | {'int': 4735} |
| `tmpfsDevShmKb` | {'int': 4735} |
| `tmpfsOtherKb` | {'int': 4735} |
| `tmpfsRunKb` | {'int': 4735} |
| `tmpfsRunUserKb` | {'int': 4735} |
| `tmpfsTailnetKb` | {'int': 4735} |
| `tmpfsTotalUsedKb` | {'int': 4735} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4735} |
| `boundedLogPssKb` | {'int': 4735} |
| `boxNodeOtherPssKb` | {'int': 4735} |
| `boxSystemPssKb` | {'int': 4735} |
| `cookiePersistPssKb` | {'int': 4735} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4735} |
| `desktopOtherPssKb` | {'int': 4735} |
| `egressTunnelPssKb` | {'int': 4735} |
| `execDaemonPrimaryPssKb` | {'int': 4735} |
| `execDaemonWindowProcesses` | {'int': 4735} |
| `execDaemonWindowPssKb` | {'int': 4735} |
| `exitWatchPssKb` | {'int': 4735} |
| `kind` | {'str': 4735} |
| `memoryTuning` | {'bool': 4735} |
| `memoryWatchPssKb` | {'int': 4735} |
| `picomPssKb` | {'int': 4735} |
| `playwrightServerPssKb` | {'int': 4735} |
| `playwrightWorkerPssKb` | {'int': 4735} |
| `sandHostPssKb` | {'int': 4735} |
| `sessionSyncPssKb` | {'int': 4735} |
| `storeFusePssKb` | {'int': 4735} |
| `supervisorPssKb` | {'int': 4735} |
| `systemdJournaldPssKb` | {'int': 4735} |
| `systemdOtherPssKb` | {'int': 4735} |
| `trustAnchorsPssKb` | {'int': 4735} |
| `uaGovernorPssKb` | {'int': 4735} |
| `unrecognizedNodeProcesses` | {'int': 4735} |
| `unrecognizedNodePssKb` | {'int': 4735} |
| `unrecognizedOtherPssKb` | {'int': 4735} |
| `webBotAuthPssKb` | {'int': 4735} |
| `websockifyPssKb` | {'int': 4735} |
| `windowRouterPssKb` | {'int': 4735} |
| `x11vncPssKb` | {'int': 4735} |
| `xfcePanelPssKb` | {'int': 4735} |
| `xfwm4PssKb` | {'int': 4735} |
| `xvfbPssKb` | {'int': 4735} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1005} |
| `kind` | {'str': 1005} |
| `source` | {'str': 1005} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4735 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
