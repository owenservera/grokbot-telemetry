# sandbox_telemetry_parse — 2027-01-02 12:42:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7759234 lines=11085
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5005 |
| `process_role_sample` | 5005 |
| `store_fuse_start` | 1063 |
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
| `chromeBrowserPssKb` | {'int': 5005} |
| `chromeGpuPssKb` | {'int': 5005} |
| `chromeOtherPssKb` | {'int': 5005} |
| `chromeProcesses` | {'int': 5005} |
| `chromeProfiles` | {'int': 5005} |
| `chromeRendererMaxPssKb` | {'int': 5005} |
| `chromeRendererPssKb` | {'int': 5005} |
| `chromeRenderers` | {'int': 5005} |
| `chromeTabs` | {'int': 5005} |
| `chromeTabsProbedProfiles` | {'int': 5005} |
| `chromeUtilityPssKb` | {'int': 5005} |
| `desktopPssKb` | {'int': 5005} |
| `hostPssKb` | {'int': 5005} |
| `initMode` | {'str': 5005} |
| `kind` | {'str': 5005} |
| `memAvailableKb` | {'int': 5005} |
| `memTotalKb` | {'int': 5005} |
| `memoryTuning` | {'bool': 5005} |
| `otherPssKb` | {'int': 5005} |
| `processes` | {'int': 5005} |
| `pssFallbackProcesses` | {'int': 5005} |
| `pssShmemKb` | {'int': 5005} |
| `shmemKb` | {'int': 5005} |
| `systemdProcesses` | {'int': 5005} |
| `systemdPssKb` | {'int': 5005} |
| `tmpfsDevShmKb` | {'int': 5005} |
| `tmpfsOtherKb` | {'int': 5005} |
| `tmpfsRunKb` | {'int': 5005} |
| `tmpfsRunUserKb` | {'int': 5005} |
| `tmpfsTailnetKb` | {'int': 5005} |
| `tmpfsTotalUsedKb` | {'int': 5005} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5005} |
| `boundedLogPssKb` | {'int': 5005} |
| `boxNodeOtherPssKb` | {'int': 5005} |
| `boxSystemPssKb` | {'int': 5005} |
| `cookiePersistPssKb` | {'int': 5005} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5005} |
| `desktopOtherPssKb` | {'int': 5005} |
| `egressTunnelPssKb` | {'int': 5005} |
| `execDaemonPrimaryPssKb` | {'int': 5005} |
| `execDaemonWindowProcesses` | {'int': 5005} |
| `execDaemonWindowPssKb` | {'int': 5005} |
| `exitWatchPssKb` | {'int': 5005} |
| `kind` | {'str': 5005} |
| `memoryTuning` | {'bool': 5005} |
| `memoryWatchPssKb` | {'int': 5005} |
| `picomPssKb` | {'int': 5005} |
| `playwrightServerPssKb` | {'int': 5005} |
| `playwrightWorkerPssKb` | {'int': 5005} |
| `sandHostPssKb` | {'int': 5005} |
| `sessionSyncPssKb` | {'int': 5005} |
| `storeFusePssKb` | {'int': 5005} |
| `supervisorPssKb` | {'int': 5005} |
| `systemdJournaldPssKb` | {'int': 5005} |
| `systemdOtherPssKb` | {'int': 5005} |
| `trustAnchorsPssKb` | {'int': 5005} |
| `uaGovernorPssKb` | {'int': 5005} |
| `unrecognizedNodeProcesses` | {'int': 5005} |
| `unrecognizedNodePssKb` | {'int': 5005} |
| `unrecognizedOtherPssKb` | {'int': 5005} |
| `webBotAuthPssKb` | {'int': 5005} |
| `websockifyPssKb` | {'int': 5005} |
| `windowRouterPssKb` | {'int': 5005} |
| `x11vncPssKb` | {'int': 5005} |
| `xfcePanelPssKb` | {'int': 5005} |
| `xfwm4PssKb` | {'int': 5005} |
| `xvfbPssKb` | {'int': 5005} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1063} |
| `kind` | {'str': 1063} |
| `source` | {'str': 1063} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5005 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
