# sandbox_telemetry_parse — 2027-01-01 13:31:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6243209 lines=8922
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4027 |
| `process_role_sample` | 4027 |
| `store_fuse_start` | 856 |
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
| `chromeBrowserPssKb` | {'int': 4027} |
| `chromeGpuPssKb` | {'int': 4027} |
| `chromeOtherPssKb` | {'int': 4027} |
| `chromeProcesses` | {'int': 4027} |
| `chromeProfiles` | {'int': 4027} |
| `chromeRendererMaxPssKb` | {'int': 4027} |
| `chromeRendererPssKb` | {'int': 4027} |
| `chromeRenderers` | {'int': 4027} |
| `chromeTabs` | {'int': 4027} |
| `chromeTabsProbedProfiles` | {'int': 4027} |
| `chromeUtilityPssKb` | {'int': 4027} |
| `desktopPssKb` | {'int': 4027} |
| `hostPssKb` | {'int': 4027} |
| `initMode` | {'str': 4027} |
| `kind` | {'str': 4027} |
| `memAvailableKb` | {'int': 4027} |
| `memTotalKb` | {'int': 4027} |
| `memoryTuning` | {'bool': 4027} |
| `otherPssKb` | {'int': 4027} |
| `processes` | {'int': 4027} |
| `pssFallbackProcesses` | {'int': 4027} |
| `pssShmemKb` | {'int': 4027} |
| `shmemKb` | {'int': 4027} |
| `systemdProcesses` | {'int': 4027} |
| `systemdPssKb` | {'int': 4027} |
| `tmpfsDevShmKb` | {'int': 4027} |
| `tmpfsOtherKb` | {'int': 4027} |
| `tmpfsRunKb` | {'int': 4027} |
| `tmpfsRunUserKb` | {'int': 4027} |
| `tmpfsTailnetKb` | {'int': 4027} |
| `tmpfsTotalUsedKb` | {'int': 4027} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4027} |
| `boundedLogPssKb` | {'int': 4027} |
| `boxNodeOtherPssKb` | {'int': 4027} |
| `boxSystemPssKb` | {'int': 4027} |
| `cookiePersistPssKb` | {'int': 4027} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4027} |
| `desktopOtherPssKb` | {'int': 4027} |
| `egressTunnelPssKb` | {'int': 4027} |
| `execDaemonPrimaryPssKb` | {'int': 4027} |
| `execDaemonWindowProcesses` | {'int': 4027} |
| `execDaemonWindowPssKb` | {'int': 4027} |
| `exitWatchPssKb` | {'int': 4027} |
| `kind` | {'str': 4027} |
| `memoryTuning` | {'bool': 4027} |
| `memoryWatchPssKb` | {'int': 4027} |
| `picomPssKb` | {'int': 4027} |
| `playwrightServerPssKb` | {'int': 4027} |
| `playwrightWorkerPssKb` | {'int': 4027} |
| `sandHostPssKb` | {'int': 4027} |
| `sessionSyncPssKb` | {'int': 4027} |
| `storeFusePssKb` | {'int': 4027} |
| `supervisorPssKb` | {'int': 4027} |
| `systemdJournaldPssKb` | {'int': 4027} |
| `systemdOtherPssKb` | {'int': 4027} |
| `trustAnchorsPssKb` | {'int': 4027} |
| `uaGovernorPssKb` | {'int': 4027} |
| `unrecognizedNodeProcesses` | {'int': 4027} |
| `unrecognizedNodePssKb` | {'int': 4027} |
| `unrecognizedOtherPssKb` | {'int': 4027} |
| `webBotAuthPssKb` | {'int': 4027} |
| `websockifyPssKb` | {'int': 4027} |
| `windowRouterPssKb` | {'int': 4027} |
| `x11vncPssKb` | {'int': 4027} |
| `xfcePanelPssKb` | {'int': 4027} |
| `xfwm4PssKb` | {'int': 4027} |
| `xvfbPssKb` | {'int': 4027} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 856} |
| `kind` | {'str': 856} |
| `source` | {'str': 856} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4027 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
