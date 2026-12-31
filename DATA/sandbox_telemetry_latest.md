# sandbox_telemetry_parse — 2026-12-31 07:35:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4332629 lines=6165
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2796 |
| `process_role_sample` | 2796 |
| `store_fuse_start` | 561 |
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
| `chromeBrowserPssKb` | {'int': 2796} |
| `chromeGpuPssKb` | {'int': 2796} |
| `chromeOtherPssKb` | {'int': 2796} |
| `chromeProcesses` | {'int': 2796} |
| `chromeProfiles` | {'int': 2796} |
| `chromeRendererMaxPssKb` | {'int': 2796} |
| `chromeRendererPssKb` | {'int': 2796} |
| `chromeRenderers` | {'int': 2796} |
| `chromeTabs` | {'int': 2796} |
| `chromeTabsProbedProfiles` | {'int': 2796} |
| `chromeUtilityPssKb` | {'int': 2796} |
| `desktopPssKb` | {'int': 2796} |
| `hostPssKb` | {'int': 2796} |
| `initMode` | {'str': 2796} |
| `kind` | {'str': 2796} |
| `memAvailableKb` | {'int': 2796} |
| `memTotalKb` | {'int': 2796} |
| `memoryTuning` | {'bool': 2796} |
| `otherPssKb` | {'int': 2796} |
| `processes` | {'int': 2796} |
| `pssFallbackProcesses` | {'int': 2796} |
| `pssShmemKb` | {'int': 2796} |
| `shmemKb` | {'int': 2796} |
| `systemdProcesses` | {'int': 2796} |
| `systemdPssKb` | {'int': 2796} |
| `tmpfsDevShmKb` | {'int': 2796} |
| `tmpfsOtherKb` | {'int': 2796} |
| `tmpfsRunKb` | {'int': 2796} |
| `tmpfsRunUserKb` | {'int': 2796} |
| `tmpfsTailnetKb` | {'int': 2796} |
| `tmpfsTotalUsedKb` | {'int': 2796} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2796} |
| `boundedLogPssKb` | {'int': 2796} |
| `boxNodeOtherPssKb` | {'int': 2796} |
| `boxSystemPssKb` | {'int': 2796} |
| `cookiePersistPssKb` | {'int': 2796} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2796} |
| `desktopOtherPssKb` | {'int': 2796} |
| `egressTunnelPssKb` | {'int': 2796} |
| `execDaemonPrimaryPssKb` | {'int': 2796} |
| `execDaemonWindowProcesses` | {'int': 2796} |
| `execDaemonWindowPssKb` | {'int': 2796} |
| `exitWatchPssKb` | {'int': 2796} |
| `kind` | {'str': 2796} |
| `memoryTuning` | {'bool': 2796} |
| `memoryWatchPssKb` | {'int': 2796} |
| `picomPssKb` | {'int': 2796} |
| `playwrightServerPssKb` | {'int': 2796} |
| `playwrightWorkerPssKb` | {'int': 2796} |
| `sandHostPssKb` | {'int': 2796} |
| `sessionSyncPssKb` | {'int': 2796} |
| `storeFusePssKb` | {'int': 2796} |
| `supervisorPssKb` | {'int': 2796} |
| `systemdJournaldPssKb` | {'int': 2796} |
| `systemdOtherPssKb` | {'int': 2796} |
| `trustAnchorsPssKb` | {'int': 2796} |
| `uaGovernorPssKb` | {'int': 2796} |
| `unrecognizedNodeProcesses` | {'int': 2796} |
| `unrecognizedNodePssKb` | {'int': 2796} |
| `unrecognizedOtherPssKb` | {'int': 2796} |
| `webBotAuthPssKb` | {'int': 2796} |
| `websockifyPssKb` | {'int': 2796} |
| `windowRouterPssKb` | {'int': 2796} |
| `x11vncPssKb` | {'int': 2796} |
| `xfcePanelPssKb` | {'int': 2796} |
| `xfwm4PssKb` | {'int': 2796} |
| `xvfbPssKb` | {'int': 2796} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 561} |
| `kind` | {'str': 561} |
| `source` | {'str': 561} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2796 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
