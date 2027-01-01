# sandbox_telemetry_parse — 2027-01-01 13:33:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6246275 lines=8926
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4029 |
| `process_role_sample` | 4029 |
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
| `chromeBrowserPssKb` | {'int': 4029} |
| `chromeGpuPssKb` | {'int': 4029} |
| `chromeOtherPssKb` | {'int': 4029} |
| `chromeProcesses` | {'int': 4029} |
| `chromeProfiles` | {'int': 4029} |
| `chromeRendererMaxPssKb` | {'int': 4029} |
| `chromeRendererPssKb` | {'int': 4029} |
| `chromeRenderers` | {'int': 4029} |
| `chromeTabs` | {'int': 4029} |
| `chromeTabsProbedProfiles` | {'int': 4029} |
| `chromeUtilityPssKb` | {'int': 4029} |
| `desktopPssKb` | {'int': 4029} |
| `hostPssKb` | {'int': 4029} |
| `initMode` | {'str': 4029} |
| `kind` | {'str': 4029} |
| `memAvailableKb` | {'int': 4029} |
| `memTotalKb` | {'int': 4029} |
| `memoryTuning` | {'bool': 4029} |
| `otherPssKb` | {'int': 4029} |
| `processes` | {'int': 4029} |
| `pssFallbackProcesses` | {'int': 4029} |
| `pssShmemKb` | {'int': 4029} |
| `shmemKb` | {'int': 4029} |
| `systemdProcesses` | {'int': 4029} |
| `systemdPssKb` | {'int': 4029} |
| `tmpfsDevShmKb` | {'int': 4029} |
| `tmpfsOtherKb` | {'int': 4029} |
| `tmpfsRunKb` | {'int': 4029} |
| `tmpfsRunUserKb` | {'int': 4029} |
| `tmpfsTailnetKb` | {'int': 4029} |
| `tmpfsTotalUsedKb` | {'int': 4029} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4029} |
| `boundedLogPssKb` | {'int': 4029} |
| `boxNodeOtherPssKb` | {'int': 4029} |
| `boxSystemPssKb` | {'int': 4029} |
| `cookiePersistPssKb` | {'int': 4029} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4029} |
| `desktopOtherPssKb` | {'int': 4029} |
| `egressTunnelPssKb` | {'int': 4029} |
| `execDaemonPrimaryPssKb` | {'int': 4029} |
| `execDaemonWindowProcesses` | {'int': 4029} |
| `execDaemonWindowPssKb` | {'int': 4029} |
| `exitWatchPssKb` | {'int': 4029} |
| `kind` | {'str': 4029} |
| `memoryTuning` | {'bool': 4029} |
| `memoryWatchPssKb` | {'int': 4029} |
| `picomPssKb` | {'int': 4029} |
| `playwrightServerPssKb` | {'int': 4029} |
| `playwrightWorkerPssKb` | {'int': 4029} |
| `sandHostPssKb` | {'int': 4029} |
| `sessionSyncPssKb` | {'int': 4029} |
| `storeFusePssKb` | {'int': 4029} |
| `supervisorPssKb` | {'int': 4029} |
| `systemdJournaldPssKb` | {'int': 4029} |
| `systemdOtherPssKb` | {'int': 4029} |
| `trustAnchorsPssKb` | {'int': 4029} |
| `uaGovernorPssKb` | {'int': 4029} |
| `unrecognizedNodeProcesses` | {'int': 4029} |
| `unrecognizedNodePssKb` | {'int': 4029} |
| `unrecognizedOtherPssKb` | {'int': 4029} |
| `webBotAuthPssKb` | {'int': 4029} |
| `websockifyPssKb` | {'int': 4029} |
| `windowRouterPssKb` | {'int': 4029} |
| `x11vncPssKb` | {'int': 4029} |
| `xfcePanelPssKb` | {'int': 4029} |
| `xfwm4PssKb` | {'int': 4029} |
| `xvfbPssKb` | {'int': 4029} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 856} |
| `kind` | {'str': 856} |
| `source` | {'str': 856} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4029 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
