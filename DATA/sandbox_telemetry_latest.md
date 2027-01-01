# sandbox_telemetry_parse — 2027-01-01 22:32:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6826137 lines=9755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4403 |
| `process_role_sample` | 4403 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4403} |
| `chromeGpuPssKb` | {'int': 4403} |
| `chromeOtherPssKb` | {'int': 4403} |
| `chromeProcesses` | {'int': 4403} |
| `chromeProfiles` | {'int': 4403} |
| `chromeRendererMaxPssKb` | {'int': 4403} |
| `chromeRendererPssKb` | {'int': 4403} |
| `chromeRenderers` | {'int': 4403} |
| `chromeTabs` | {'int': 4403} |
| `chromeTabsProbedProfiles` | {'int': 4403} |
| `chromeUtilityPssKb` | {'int': 4403} |
| `desktopPssKb` | {'int': 4403} |
| `hostPssKb` | {'int': 4403} |
| `initMode` | {'str': 4403} |
| `kind` | {'str': 4403} |
| `memAvailableKb` | {'int': 4403} |
| `memTotalKb` | {'int': 4403} |
| `memoryTuning` | {'bool': 4403} |
| `otherPssKb` | {'int': 4403} |
| `processes` | {'int': 4403} |
| `pssFallbackProcesses` | {'int': 4403} |
| `pssShmemKb` | {'int': 4403} |
| `shmemKb` | {'int': 4403} |
| `systemdProcesses` | {'int': 4403} |
| `systemdPssKb` | {'int': 4403} |
| `tmpfsDevShmKb` | {'int': 4403} |
| `tmpfsOtherKb` | {'int': 4403} |
| `tmpfsRunKb` | {'int': 4403} |
| `tmpfsRunUserKb` | {'int': 4403} |
| `tmpfsTailnetKb` | {'int': 4403} |
| `tmpfsTotalUsedKb` | {'int': 4403} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4403} |
| `boundedLogPssKb` | {'int': 4403} |
| `boxNodeOtherPssKb` | {'int': 4403} |
| `boxSystemPssKb` | {'int': 4403} |
| `cookiePersistPssKb` | {'int': 4403} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4403} |
| `desktopOtherPssKb` | {'int': 4403} |
| `egressTunnelPssKb` | {'int': 4403} |
| `execDaemonPrimaryPssKb` | {'int': 4403} |
| `execDaemonWindowProcesses` | {'int': 4403} |
| `execDaemonWindowPssKb` | {'int': 4403} |
| `exitWatchPssKb` | {'int': 4403} |
| `kind` | {'str': 4403} |
| `memoryTuning` | {'bool': 4403} |
| `memoryWatchPssKb` | {'int': 4403} |
| `picomPssKb` | {'int': 4403} |
| `playwrightServerPssKb` | {'int': 4403} |
| `playwrightWorkerPssKb` | {'int': 4403} |
| `sandHostPssKb` | {'int': 4403} |
| `sessionSyncPssKb` | {'int': 4403} |
| `storeFusePssKb` | {'int': 4403} |
| `supervisorPssKb` | {'int': 4403} |
| `systemdJournaldPssKb` | {'int': 4403} |
| `systemdOtherPssKb` | {'int': 4403} |
| `trustAnchorsPssKb` | {'int': 4403} |
| `uaGovernorPssKb` | {'int': 4403} |
| `unrecognizedNodeProcesses` | {'int': 4403} |
| `unrecognizedNodePssKb` | {'int': 4403} |
| `unrecognizedOtherPssKb` | {'int': 4403} |
| `webBotAuthPssKb` | {'int': 4403} |
| `websockifyPssKb` | {'int': 4403} |
| `windowRouterPssKb` | {'int': 4403} |
| `x11vncPssKb` | {'int': 4403} |
| `xfcePanelPssKb` | {'int': 4403} |
| `xfwm4PssKb` | {'int': 4403} |
| `xvfbPssKb` | {'int': 4403} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4403 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
