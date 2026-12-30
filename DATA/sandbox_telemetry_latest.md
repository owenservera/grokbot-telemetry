# sandbox_telemetry_parse — 2026-12-30 16:48:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3377272 lines=4796
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2180 |
| `process_role_sample` | 2180 |
| `store_fuse_start` | 428 |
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
| `chromeBrowserPssKb` | {'int': 2180} |
| `chromeGpuPssKb` | {'int': 2180} |
| `chromeOtherPssKb` | {'int': 2180} |
| `chromeProcesses` | {'int': 2180} |
| `chromeProfiles` | {'int': 2180} |
| `chromeRendererMaxPssKb` | {'int': 2180} |
| `chromeRendererPssKb` | {'int': 2180} |
| `chromeRenderers` | {'int': 2180} |
| `chromeTabs` | {'int': 2180} |
| `chromeTabsProbedProfiles` | {'int': 2180} |
| `chromeUtilityPssKb` | {'int': 2180} |
| `desktopPssKb` | {'int': 2180} |
| `hostPssKb` | {'int': 2180} |
| `initMode` | {'str': 2180} |
| `kind` | {'str': 2180} |
| `memAvailableKb` | {'int': 2180} |
| `memTotalKb` | {'int': 2180} |
| `memoryTuning` | {'bool': 2180} |
| `otherPssKb` | {'int': 2180} |
| `processes` | {'int': 2180} |
| `pssFallbackProcesses` | {'int': 2180} |
| `pssShmemKb` | {'int': 2180} |
| `shmemKb` | {'int': 2180} |
| `systemdProcesses` | {'int': 2180} |
| `systemdPssKb` | {'int': 2180} |
| `tmpfsDevShmKb` | {'int': 2180} |
| `tmpfsOtherKb` | {'int': 2180} |
| `tmpfsRunKb` | {'int': 2180} |
| `tmpfsRunUserKb` | {'int': 2180} |
| `tmpfsTailnetKb` | {'int': 2180} |
| `tmpfsTotalUsedKb` | {'int': 2180} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2180} |
| `boundedLogPssKb` | {'int': 2180} |
| `boxNodeOtherPssKb` | {'int': 2180} |
| `boxSystemPssKb` | {'int': 2180} |
| `cookiePersistPssKb` | {'int': 2180} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2180} |
| `desktopOtherPssKb` | {'int': 2180} |
| `egressTunnelPssKb` | {'int': 2180} |
| `execDaemonPrimaryPssKb` | {'int': 2180} |
| `execDaemonWindowProcesses` | {'int': 2180} |
| `execDaemonWindowPssKb` | {'int': 2180} |
| `exitWatchPssKb` | {'int': 2180} |
| `kind` | {'str': 2180} |
| `memoryTuning` | {'bool': 2180} |
| `memoryWatchPssKb` | {'int': 2180} |
| `picomPssKb` | {'int': 2180} |
| `playwrightServerPssKb` | {'int': 2180} |
| `playwrightWorkerPssKb` | {'int': 2180} |
| `sandHostPssKb` | {'int': 2180} |
| `sessionSyncPssKb` | {'int': 2180} |
| `storeFusePssKb` | {'int': 2180} |
| `supervisorPssKb` | {'int': 2180} |
| `systemdJournaldPssKb` | {'int': 2180} |
| `systemdOtherPssKb` | {'int': 2180} |
| `trustAnchorsPssKb` | {'int': 2180} |
| `uaGovernorPssKb` | {'int': 2180} |
| `unrecognizedNodeProcesses` | {'int': 2180} |
| `unrecognizedNodePssKb` | {'int': 2180} |
| `unrecognizedOtherPssKb` | {'int': 2180} |
| `webBotAuthPssKb` | {'int': 2180} |
| `websockifyPssKb` | {'int': 2180} |
| `windowRouterPssKb` | {'int': 2180} |
| `x11vncPssKb` | {'int': 2180} |
| `xfcePanelPssKb` | {'int': 2180} |
| `xfwm4PssKb` | {'int': 2180} |
| `xvfbPssKb` | {'int': 2180} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 428} |
| `kind` | {'str': 428} |
| `source` | {'str': 428} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2180 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
