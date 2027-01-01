# sandbox_telemetry_parse — 2027-01-01 20:23:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6682237 lines=9553
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4310 |
| `process_role_sample` | 4310 |
| `store_fuse_start` | 921 |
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
| `chromeBrowserPssKb` | {'int': 4310} |
| `chromeGpuPssKb` | {'int': 4310} |
| `chromeOtherPssKb` | {'int': 4310} |
| `chromeProcesses` | {'int': 4310} |
| `chromeProfiles` | {'int': 4310} |
| `chromeRendererMaxPssKb` | {'int': 4310} |
| `chromeRendererPssKb` | {'int': 4310} |
| `chromeRenderers` | {'int': 4310} |
| `chromeTabs` | {'int': 4310} |
| `chromeTabsProbedProfiles` | {'int': 4310} |
| `chromeUtilityPssKb` | {'int': 4310} |
| `desktopPssKb` | {'int': 4310} |
| `hostPssKb` | {'int': 4310} |
| `initMode` | {'str': 4310} |
| `kind` | {'str': 4310} |
| `memAvailableKb` | {'int': 4310} |
| `memTotalKb` | {'int': 4310} |
| `memoryTuning` | {'bool': 4310} |
| `otherPssKb` | {'int': 4310} |
| `processes` | {'int': 4310} |
| `pssFallbackProcesses` | {'int': 4310} |
| `pssShmemKb` | {'int': 4310} |
| `shmemKb` | {'int': 4310} |
| `systemdProcesses` | {'int': 4310} |
| `systemdPssKb` | {'int': 4310} |
| `tmpfsDevShmKb` | {'int': 4310} |
| `tmpfsOtherKb` | {'int': 4310} |
| `tmpfsRunKb` | {'int': 4310} |
| `tmpfsRunUserKb` | {'int': 4310} |
| `tmpfsTailnetKb` | {'int': 4310} |
| `tmpfsTotalUsedKb` | {'int': 4310} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4310} |
| `boundedLogPssKb` | {'int': 4310} |
| `boxNodeOtherPssKb` | {'int': 4310} |
| `boxSystemPssKb` | {'int': 4310} |
| `cookiePersistPssKb` | {'int': 4310} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4310} |
| `desktopOtherPssKb` | {'int': 4310} |
| `egressTunnelPssKb` | {'int': 4310} |
| `execDaemonPrimaryPssKb` | {'int': 4310} |
| `execDaemonWindowProcesses` | {'int': 4310} |
| `execDaemonWindowPssKb` | {'int': 4310} |
| `exitWatchPssKb` | {'int': 4310} |
| `kind` | {'str': 4310} |
| `memoryTuning` | {'bool': 4310} |
| `memoryWatchPssKb` | {'int': 4310} |
| `picomPssKb` | {'int': 4310} |
| `playwrightServerPssKb` | {'int': 4310} |
| `playwrightWorkerPssKb` | {'int': 4310} |
| `sandHostPssKb` | {'int': 4310} |
| `sessionSyncPssKb` | {'int': 4310} |
| `storeFusePssKb` | {'int': 4310} |
| `supervisorPssKb` | {'int': 4310} |
| `systemdJournaldPssKb` | {'int': 4310} |
| `systemdOtherPssKb` | {'int': 4310} |
| `trustAnchorsPssKb` | {'int': 4310} |
| `uaGovernorPssKb` | {'int': 4310} |
| `unrecognizedNodeProcesses` | {'int': 4310} |
| `unrecognizedNodePssKb` | {'int': 4310} |
| `unrecognizedOtherPssKb` | {'int': 4310} |
| `webBotAuthPssKb` | {'int': 4310} |
| `websockifyPssKb` | {'int': 4310} |
| `windowRouterPssKb` | {'int': 4310} |
| `x11vncPssKb` | {'int': 4310} |
| `xfcePanelPssKb` | {'int': 4310} |
| `xfwm4PssKb` | {'int': 4310} |
| `xvfbPssKb` | {'int': 4310} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 921} |
| `kind` | {'str': 921} |
| `source` | {'str': 921} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4310 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
