# sandbox_telemetry_parse — 2026-12-31 09:13:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4430358 lines=6305
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2859 |
| `process_role_sample` | 2859 |
| `store_fuse_start` | 575 |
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
| `chromeBrowserPssKb` | {'int': 2859} |
| `chromeGpuPssKb` | {'int': 2859} |
| `chromeOtherPssKb` | {'int': 2859} |
| `chromeProcesses` | {'int': 2859} |
| `chromeProfiles` | {'int': 2859} |
| `chromeRendererMaxPssKb` | {'int': 2859} |
| `chromeRendererPssKb` | {'int': 2859} |
| `chromeRenderers` | {'int': 2859} |
| `chromeTabs` | {'int': 2859} |
| `chromeTabsProbedProfiles` | {'int': 2859} |
| `chromeUtilityPssKb` | {'int': 2859} |
| `desktopPssKb` | {'int': 2859} |
| `hostPssKb` | {'int': 2859} |
| `initMode` | {'str': 2859} |
| `kind` | {'str': 2859} |
| `memAvailableKb` | {'int': 2859} |
| `memTotalKb` | {'int': 2859} |
| `memoryTuning` | {'bool': 2859} |
| `otherPssKb` | {'int': 2859} |
| `processes` | {'int': 2859} |
| `pssFallbackProcesses` | {'int': 2859} |
| `pssShmemKb` | {'int': 2859} |
| `shmemKb` | {'int': 2859} |
| `systemdProcesses` | {'int': 2859} |
| `systemdPssKb` | {'int': 2859} |
| `tmpfsDevShmKb` | {'int': 2859} |
| `tmpfsOtherKb` | {'int': 2859} |
| `tmpfsRunKb` | {'int': 2859} |
| `tmpfsRunUserKb` | {'int': 2859} |
| `tmpfsTailnetKb` | {'int': 2859} |
| `tmpfsTotalUsedKb` | {'int': 2859} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2859} |
| `boundedLogPssKb` | {'int': 2859} |
| `boxNodeOtherPssKb` | {'int': 2859} |
| `boxSystemPssKb` | {'int': 2859} |
| `cookiePersistPssKb` | {'int': 2859} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2859} |
| `desktopOtherPssKb` | {'int': 2859} |
| `egressTunnelPssKb` | {'int': 2859} |
| `execDaemonPrimaryPssKb` | {'int': 2859} |
| `execDaemonWindowProcesses` | {'int': 2859} |
| `execDaemonWindowPssKb` | {'int': 2859} |
| `exitWatchPssKb` | {'int': 2859} |
| `kind` | {'str': 2859} |
| `memoryTuning` | {'bool': 2859} |
| `memoryWatchPssKb` | {'int': 2859} |
| `picomPssKb` | {'int': 2859} |
| `playwrightServerPssKb` | {'int': 2859} |
| `playwrightWorkerPssKb` | {'int': 2859} |
| `sandHostPssKb` | {'int': 2859} |
| `sessionSyncPssKb` | {'int': 2859} |
| `storeFusePssKb` | {'int': 2859} |
| `supervisorPssKb` | {'int': 2859} |
| `systemdJournaldPssKb` | {'int': 2859} |
| `systemdOtherPssKb` | {'int': 2859} |
| `trustAnchorsPssKb` | {'int': 2859} |
| `uaGovernorPssKb` | {'int': 2859} |
| `unrecognizedNodeProcesses` | {'int': 2859} |
| `unrecognizedNodePssKb` | {'int': 2859} |
| `unrecognizedOtherPssKb` | {'int': 2859} |
| `webBotAuthPssKb` | {'int': 2859} |
| `websockifyPssKb` | {'int': 2859} |
| `windowRouterPssKb` | {'int': 2859} |
| `x11vncPssKb` | {'int': 2859} |
| `xfcePanelPssKb` | {'int': 2859} |
| `xfwm4PssKb` | {'int': 2859} |
| `xvfbPssKb` | {'int': 2859} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 575} |
| `kind` | {'str': 575} |
| `source` | {'str': 575} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2859 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
