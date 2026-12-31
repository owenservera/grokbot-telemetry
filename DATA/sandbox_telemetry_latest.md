# sandbox_telemetry_parse — 2027-01-01 00:30:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5421780 lines=7732
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3498 |
| `process_role_sample` | 3498 |
| `store_fuse_start` | 724 |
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
| `chromeBrowserPssKb` | {'int': 3498} |
| `chromeGpuPssKb` | {'int': 3498} |
| `chromeOtherPssKb` | {'int': 3498} |
| `chromeProcesses` | {'int': 3498} |
| `chromeProfiles` | {'int': 3498} |
| `chromeRendererMaxPssKb` | {'int': 3498} |
| `chromeRendererPssKb` | {'int': 3498} |
| `chromeRenderers` | {'int': 3498} |
| `chromeTabs` | {'int': 3498} |
| `chromeTabsProbedProfiles` | {'int': 3498} |
| `chromeUtilityPssKb` | {'int': 3498} |
| `desktopPssKb` | {'int': 3498} |
| `hostPssKb` | {'int': 3498} |
| `initMode` | {'str': 3498} |
| `kind` | {'str': 3498} |
| `memAvailableKb` | {'int': 3498} |
| `memTotalKb` | {'int': 3498} |
| `memoryTuning` | {'bool': 3498} |
| `otherPssKb` | {'int': 3498} |
| `processes` | {'int': 3498} |
| `pssFallbackProcesses` | {'int': 3498} |
| `pssShmemKb` | {'int': 3498} |
| `shmemKb` | {'int': 3498} |
| `systemdProcesses` | {'int': 3498} |
| `systemdPssKb` | {'int': 3498} |
| `tmpfsDevShmKb` | {'int': 3498} |
| `tmpfsOtherKb` | {'int': 3498} |
| `tmpfsRunKb` | {'int': 3498} |
| `tmpfsRunUserKb` | {'int': 3498} |
| `tmpfsTailnetKb` | {'int': 3498} |
| `tmpfsTotalUsedKb` | {'int': 3498} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3498} |
| `boundedLogPssKb` | {'int': 3498} |
| `boxNodeOtherPssKb` | {'int': 3498} |
| `boxSystemPssKb` | {'int': 3498} |
| `cookiePersistPssKb` | {'int': 3498} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3498} |
| `desktopOtherPssKb` | {'int': 3498} |
| `egressTunnelPssKb` | {'int': 3498} |
| `execDaemonPrimaryPssKb` | {'int': 3498} |
| `execDaemonWindowProcesses` | {'int': 3498} |
| `execDaemonWindowPssKb` | {'int': 3498} |
| `exitWatchPssKb` | {'int': 3498} |
| `kind` | {'str': 3498} |
| `memoryTuning` | {'bool': 3498} |
| `memoryWatchPssKb` | {'int': 3498} |
| `picomPssKb` | {'int': 3498} |
| `playwrightServerPssKb` | {'int': 3498} |
| `playwrightWorkerPssKb` | {'int': 3498} |
| `sandHostPssKb` | {'int': 3498} |
| `sessionSyncPssKb` | {'int': 3498} |
| `storeFusePssKb` | {'int': 3498} |
| `supervisorPssKb` | {'int': 3498} |
| `systemdJournaldPssKb` | {'int': 3498} |
| `systemdOtherPssKb` | {'int': 3498} |
| `trustAnchorsPssKb` | {'int': 3498} |
| `uaGovernorPssKb` | {'int': 3498} |
| `unrecognizedNodeProcesses` | {'int': 3498} |
| `unrecognizedNodePssKb` | {'int': 3498} |
| `unrecognizedOtherPssKb` | {'int': 3498} |
| `webBotAuthPssKb` | {'int': 3498} |
| `websockifyPssKb` | {'int': 3498} |
| `windowRouterPssKb` | {'int': 3498} |
| `x11vncPssKb` | {'int': 3498} |
| `xfcePanelPssKb` | {'int': 3498} |
| `xfwm4PssKb` | {'int': 3498} |
| `xvfbPssKb` | {'int': 3498} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 724} |
| `kind` | {'str': 724} |
| `source` | {'str': 724} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3498 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
