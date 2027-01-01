# sandbox_telemetry_parse — 2027-01-01 12:57:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6204468 lines=8867
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4002 |
| `process_role_sample` | 4002 |
| `store_fuse_start` | 851 |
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
| `chromeBrowserPssKb` | {'int': 4002} |
| `chromeGpuPssKb` | {'int': 4002} |
| `chromeOtherPssKb` | {'int': 4002} |
| `chromeProcesses` | {'int': 4002} |
| `chromeProfiles` | {'int': 4002} |
| `chromeRendererMaxPssKb` | {'int': 4002} |
| `chromeRendererPssKb` | {'int': 4002} |
| `chromeRenderers` | {'int': 4002} |
| `chromeTabs` | {'int': 4002} |
| `chromeTabsProbedProfiles` | {'int': 4002} |
| `chromeUtilityPssKb` | {'int': 4002} |
| `desktopPssKb` | {'int': 4002} |
| `hostPssKb` | {'int': 4002} |
| `initMode` | {'str': 4002} |
| `kind` | {'str': 4002} |
| `memAvailableKb` | {'int': 4002} |
| `memTotalKb` | {'int': 4002} |
| `memoryTuning` | {'bool': 4002} |
| `otherPssKb` | {'int': 4002} |
| `processes` | {'int': 4002} |
| `pssFallbackProcesses` | {'int': 4002} |
| `pssShmemKb` | {'int': 4002} |
| `shmemKb` | {'int': 4002} |
| `systemdProcesses` | {'int': 4002} |
| `systemdPssKb` | {'int': 4002} |
| `tmpfsDevShmKb` | {'int': 4002} |
| `tmpfsOtherKb` | {'int': 4002} |
| `tmpfsRunKb` | {'int': 4002} |
| `tmpfsRunUserKb` | {'int': 4002} |
| `tmpfsTailnetKb` | {'int': 4002} |
| `tmpfsTotalUsedKb` | {'int': 4002} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4002} |
| `boundedLogPssKb` | {'int': 4002} |
| `boxNodeOtherPssKb` | {'int': 4002} |
| `boxSystemPssKb` | {'int': 4002} |
| `cookiePersistPssKb` | {'int': 4002} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4002} |
| `desktopOtherPssKb` | {'int': 4002} |
| `egressTunnelPssKb` | {'int': 4002} |
| `execDaemonPrimaryPssKb` | {'int': 4002} |
| `execDaemonWindowProcesses` | {'int': 4002} |
| `execDaemonWindowPssKb` | {'int': 4002} |
| `exitWatchPssKb` | {'int': 4002} |
| `kind` | {'str': 4002} |
| `memoryTuning` | {'bool': 4002} |
| `memoryWatchPssKb` | {'int': 4002} |
| `picomPssKb` | {'int': 4002} |
| `playwrightServerPssKb` | {'int': 4002} |
| `playwrightWorkerPssKb` | {'int': 4002} |
| `sandHostPssKb` | {'int': 4002} |
| `sessionSyncPssKb` | {'int': 4002} |
| `storeFusePssKb` | {'int': 4002} |
| `supervisorPssKb` | {'int': 4002} |
| `systemdJournaldPssKb` | {'int': 4002} |
| `systemdOtherPssKb` | {'int': 4002} |
| `trustAnchorsPssKb` | {'int': 4002} |
| `uaGovernorPssKb` | {'int': 4002} |
| `unrecognizedNodeProcesses` | {'int': 4002} |
| `unrecognizedNodePssKb` | {'int': 4002} |
| `unrecognizedOtherPssKb` | {'int': 4002} |
| `webBotAuthPssKb` | {'int': 4002} |
| `websockifyPssKb` | {'int': 4002} |
| `windowRouterPssKb` | {'int': 4002} |
| `x11vncPssKb` | {'int': 4002} |
| `xfcePanelPssKb` | {'int': 4002} |
| `xfwm4PssKb` | {'int': 4002} |
| `xvfbPssKb` | {'int': 4002} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 851} |
| `kind` | {'str': 851} |
| `source` | {'str': 851} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4002 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
