# sandbox_telemetry_parse — 2026-12-29 00:21:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=681111 lines=979
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 439 |
| `process_role_sample` | 439 |
| `store_fuse_start` | 93 |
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
| `chromeBrowserPssKb` | {'int': 439} |
| `chromeGpuPssKb` | {'int': 439} |
| `chromeOtherPssKb` | {'int': 439} |
| `chromeProcesses` | {'int': 439} |
| `chromeProfiles` | {'int': 439} |
| `chromeRendererMaxPssKb` | {'int': 439} |
| `chromeRendererPssKb` | {'int': 439} |
| `chromeRenderers` | {'int': 439} |
| `chromeTabs` | {'int': 439} |
| `chromeTabsProbedProfiles` | {'int': 439} |
| `chromeUtilityPssKb` | {'int': 439} |
| `desktopPssKb` | {'int': 439} |
| `hostPssKb` | {'int': 439} |
| `initMode` | {'str': 439} |
| `kind` | {'str': 439} |
| `memAvailableKb` | {'int': 439} |
| `memTotalKb` | {'int': 439} |
| `memoryTuning` | {'bool': 439} |
| `otherPssKb` | {'int': 439} |
| `processes` | {'int': 439} |
| `pssFallbackProcesses` | {'int': 439} |
| `pssShmemKb` | {'int': 439} |
| `shmemKb` | {'int': 439} |
| `systemdProcesses` | {'int': 439} |
| `systemdPssKb` | {'int': 439} |
| `tmpfsDevShmKb` | {'int': 439} |
| `tmpfsOtherKb` | {'int': 439} |
| `tmpfsRunKb` | {'int': 439} |
| `tmpfsRunUserKb` | {'int': 439} |
| `tmpfsTailnetKb` | {'int': 439} |
| `tmpfsTotalUsedKb` | {'int': 439} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 439} |
| `boundedLogPssKb` | {'int': 439} |
| `boxNodeOtherPssKb` | {'int': 439} |
| `boxSystemPssKb` | {'int': 439} |
| `cookiePersistPssKb` | {'int': 439} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 439} |
| `desktopOtherPssKb` | {'int': 439} |
| `egressTunnelPssKb` | {'int': 439} |
| `execDaemonPrimaryPssKb` | {'int': 439} |
| `execDaemonWindowProcesses` | {'int': 439} |
| `execDaemonWindowPssKb` | {'int': 439} |
| `exitWatchPssKb` | {'int': 439} |
| `kind` | {'str': 439} |
| `memoryTuning` | {'bool': 439} |
| `memoryWatchPssKb` | {'int': 439} |
| `picomPssKb` | {'int': 439} |
| `playwrightServerPssKb` | {'int': 439} |
| `playwrightWorkerPssKb` | {'int': 439} |
| `sandHostPssKb` | {'int': 439} |
| `sessionSyncPssKb` | {'int': 439} |
| `storeFusePssKb` | {'int': 439} |
| `supervisorPssKb` | {'int': 439} |
| `systemdJournaldPssKb` | {'int': 439} |
| `systemdOtherPssKb` | {'int': 439} |
| `trustAnchorsPssKb` | {'int': 439} |
| `uaGovernorPssKb` | {'int': 439} |
| `unrecognizedNodeProcesses` | {'int': 439} |
| `unrecognizedNodePssKb` | {'int': 439} |
| `unrecognizedOtherPssKb` | {'int': 439} |
| `webBotAuthPssKb` | {'int': 439} |
| `websockifyPssKb` | {'int': 439} |
| `windowRouterPssKb` | {'int': 439} |
| `x11vncPssKb` | {'int': 439} |
| `xfcePanelPssKb` | {'int': 439} |
| `xfwm4PssKb` | {'int': 439} |
| `xvfbPssKb` | {'int': 439} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 93} |
| `kind` | {'str': 93} |
| `source` | {'str': 93} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=439 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
