# sandbox_telemetry_parse — 2027-01-01 19:35:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6630939 lines=9478
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4277 |
| `process_role_sample` | 4277 |
| `store_fuse_start` | 912 |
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
| `chromeBrowserPssKb` | {'int': 4277} |
| `chromeGpuPssKb` | {'int': 4277} |
| `chromeOtherPssKb` | {'int': 4277} |
| `chromeProcesses` | {'int': 4277} |
| `chromeProfiles` | {'int': 4277} |
| `chromeRendererMaxPssKb` | {'int': 4277} |
| `chromeRendererPssKb` | {'int': 4277} |
| `chromeRenderers` | {'int': 4277} |
| `chromeTabs` | {'int': 4277} |
| `chromeTabsProbedProfiles` | {'int': 4277} |
| `chromeUtilityPssKb` | {'int': 4277} |
| `desktopPssKb` | {'int': 4277} |
| `hostPssKb` | {'int': 4277} |
| `initMode` | {'str': 4277} |
| `kind` | {'str': 4277} |
| `memAvailableKb` | {'int': 4277} |
| `memTotalKb` | {'int': 4277} |
| `memoryTuning` | {'bool': 4277} |
| `otherPssKb` | {'int': 4277} |
| `processes` | {'int': 4277} |
| `pssFallbackProcesses` | {'int': 4277} |
| `pssShmemKb` | {'int': 4277} |
| `shmemKb` | {'int': 4277} |
| `systemdProcesses` | {'int': 4277} |
| `systemdPssKb` | {'int': 4277} |
| `tmpfsDevShmKb` | {'int': 4277} |
| `tmpfsOtherKb` | {'int': 4277} |
| `tmpfsRunKb` | {'int': 4277} |
| `tmpfsRunUserKb` | {'int': 4277} |
| `tmpfsTailnetKb` | {'int': 4277} |
| `tmpfsTotalUsedKb` | {'int': 4277} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4277} |
| `boundedLogPssKb` | {'int': 4277} |
| `boxNodeOtherPssKb` | {'int': 4277} |
| `boxSystemPssKb` | {'int': 4277} |
| `cookiePersistPssKb` | {'int': 4277} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4277} |
| `desktopOtherPssKb` | {'int': 4277} |
| `egressTunnelPssKb` | {'int': 4277} |
| `execDaemonPrimaryPssKb` | {'int': 4277} |
| `execDaemonWindowProcesses` | {'int': 4277} |
| `execDaemonWindowPssKb` | {'int': 4277} |
| `exitWatchPssKb` | {'int': 4277} |
| `kind` | {'str': 4277} |
| `memoryTuning` | {'bool': 4277} |
| `memoryWatchPssKb` | {'int': 4277} |
| `picomPssKb` | {'int': 4277} |
| `playwrightServerPssKb` | {'int': 4277} |
| `playwrightWorkerPssKb` | {'int': 4277} |
| `sandHostPssKb` | {'int': 4277} |
| `sessionSyncPssKb` | {'int': 4277} |
| `storeFusePssKb` | {'int': 4277} |
| `supervisorPssKb` | {'int': 4277} |
| `systemdJournaldPssKb` | {'int': 4277} |
| `systemdOtherPssKb` | {'int': 4277} |
| `trustAnchorsPssKb` | {'int': 4277} |
| `uaGovernorPssKb` | {'int': 4277} |
| `unrecognizedNodeProcesses` | {'int': 4277} |
| `unrecognizedNodePssKb` | {'int': 4277} |
| `unrecognizedOtherPssKb` | {'int': 4277} |
| `webBotAuthPssKb` | {'int': 4277} |
| `websockifyPssKb` | {'int': 4277} |
| `windowRouterPssKb` | {'int': 4277} |
| `x11vncPssKb` | {'int': 4277} |
| `xfcePanelPssKb` | {'int': 4277} |
| `xfwm4PssKb` | {'int': 4277} |
| `xvfbPssKb` | {'int': 4277} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 912} |
| `kind` | {'str': 912} |
| `source` | {'str': 912} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4277 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
