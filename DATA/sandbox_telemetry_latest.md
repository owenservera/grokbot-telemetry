# sandbox_telemetry_parse — 2026-12-29 10:41:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1374861 lines=1959
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 887 |
| `process_role_sample` | 887 |
| `store_fuse_start` | 177 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 887} |
| `chromeGpuPssKb` | {'int': 887} |
| `chromeOtherPssKb` | {'int': 887} |
| `chromeProcesses` | {'int': 887} |
| `chromeProfiles` | {'int': 887} |
| `chromeRendererMaxPssKb` | {'int': 887} |
| `chromeRendererPssKb` | {'int': 887} |
| `chromeRenderers` | {'int': 887} |
| `chromeTabs` | {'int': 887} |
| `chromeTabsProbedProfiles` | {'int': 887} |
| `chromeUtilityPssKb` | {'int': 887} |
| `desktopPssKb` | {'int': 887} |
| `hostPssKb` | {'int': 887} |
| `initMode` | {'str': 887} |
| `kind` | {'str': 887} |
| `memAvailableKb` | {'int': 887} |
| `memTotalKb` | {'int': 887} |
| `memoryTuning` | {'bool': 887} |
| `otherPssKb` | {'int': 887} |
| `processes` | {'int': 887} |
| `pssFallbackProcesses` | {'int': 887} |
| `pssShmemKb` | {'int': 887} |
| `shmemKb` | {'int': 887} |
| `systemdProcesses` | {'int': 887} |
| `systemdPssKb` | {'int': 887} |
| `tmpfsDevShmKb` | {'int': 887} |
| `tmpfsOtherKb` | {'int': 887} |
| `tmpfsRunKb` | {'int': 887} |
| `tmpfsRunUserKb` | {'int': 887} |
| `tmpfsTailnetKb` | {'int': 887} |
| `tmpfsTotalUsedKb` | {'int': 887} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 887} |
| `boundedLogPssKb` | {'int': 887} |
| `boxNodeOtherPssKb` | {'int': 887} |
| `boxSystemPssKb` | {'int': 887} |
| `cookiePersistPssKb` | {'int': 887} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 887} |
| `desktopOtherPssKb` | {'int': 887} |
| `egressTunnelPssKb` | {'int': 887} |
| `execDaemonPrimaryPssKb` | {'int': 887} |
| `execDaemonWindowProcesses` | {'int': 887} |
| `execDaemonWindowPssKb` | {'int': 887} |
| `exitWatchPssKb` | {'int': 887} |
| `kind` | {'str': 887} |
| `memoryTuning` | {'bool': 887} |
| `memoryWatchPssKb` | {'int': 887} |
| `picomPssKb` | {'int': 887} |
| `playwrightServerPssKb` | {'int': 887} |
| `playwrightWorkerPssKb` | {'int': 887} |
| `sandHostPssKb` | {'int': 887} |
| `sessionSyncPssKb` | {'int': 887} |
| `storeFusePssKb` | {'int': 887} |
| `supervisorPssKb` | {'int': 887} |
| `systemdJournaldPssKb` | {'int': 887} |
| `systemdOtherPssKb` | {'int': 887} |
| `trustAnchorsPssKb` | {'int': 887} |
| `uaGovernorPssKb` | {'int': 887} |
| `unrecognizedNodeProcesses` | {'int': 887} |
| `unrecognizedNodePssKb` | {'int': 887} |
| `unrecognizedOtherPssKb` | {'int': 887} |
| `webBotAuthPssKb` | {'int': 887} |
| `websockifyPssKb` | {'int': 887} |
| `windowRouterPssKb` | {'int': 887} |
| `x11vncPssKb` | {'int': 887} |
| `xfcePanelPssKb` | {'int': 887} |
| `xfwm4PssKb` | {'int': 887} |
| `xvfbPssKb` | {'int': 887} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 177} |
| `kind` | {'str': 177} |
| `source` | {'str': 177} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=887 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
