# sandbox_telemetry_parse — 2026-12-29 12:19:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1478655 lines=2107
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 954 |
| `process_role_sample` | 954 |
| `store_fuse_start` | 191 |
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
| `chromeBrowserPssKb` | {'int': 954} |
| `chromeGpuPssKb` | {'int': 954} |
| `chromeOtherPssKb` | {'int': 954} |
| `chromeProcesses` | {'int': 954} |
| `chromeProfiles` | {'int': 954} |
| `chromeRendererMaxPssKb` | {'int': 954} |
| `chromeRendererPssKb` | {'int': 954} |
| `chromeRenderers` | {'int': 954} |
| `chromeTabs` | {'int': 954} |
| `chromeTabsProbedProfiles` | {'int': 954} |
| `chromeUtilityPssKb` | {'int': 954} |
| `desktopPssKb` | {'int': 954} |
| `hostPssKb` | {'int': 954} |
| `initMode` | {'str': 954} |
| `kind` | {'str': 954} |
| `memAvailableKb` | {'int': 954} |
| `memTotalKb` | {'int': 954} |
| `memoryTuning` | {'bool': 954} |
| `otherPssKb` | {'int': 954} |
| `processes` | {'int': 954} |
| `pssFallbackProcesses` | {'int': 954} |
| `pssShmemKb` | {'int': 954} |
| `shmemKb` | {'int': 954} |
| `systemdProcesses` | {'int': 954} |
| `systemdPssKb` | {'int': 954} |
| `tmpfsDevShmKb` | {'int': 954} |
| `tmpfsOtherKb` | {'int': 954} |
| `tmpfsRunKb` | {'int': 954} |
| `tmpfsRunUserKb` | {'int': 954} |
| `tmpfsTailnetKb` | {'int': 954} |
| `tmpfsTotalUsedKb` | {'int': 954} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 954} |
| `boundedLogPssKb` | {'int': 954} |
| `boxNodeOtherPssKb` | {'int': 954} |
| `boxSystemPssKb` | {'int': 954} |
| `cookiePersistPssKb` | {'int': 954} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 954} |
| `desktopOtherPssKb` | {'int': 954} |
| `egressTunnelPssKb` | {'int': 954} |
| `execDaemonPrimaryPssKb` | {'int': 954} |
| `execDaemonWindowProcesses` | {'int': 954} |
| `execDaemonWindowPssKb` | {'int': 954} |
| `exitWatchPssKb` | {'int': 954} |
| `kind` | {'str': 954} |
| `memoryTuning` | {'bool': 954} |
| `memoryWatchPssKb` | {'int': 954} |
| `picomPssKb` | {'int': 954} |
| `playwrightServerPssKb` | {'int': 954} |
| `playwrightWorkerPssKb` | {'int': 954} |
| `sandHostPssKb` | {'int': 954} |
| `sessionSyncPssKb` | {'int': 954} |
| `storeFusePssKb` | {'int': 954} |
| `supervisorPssKb` | {'int': 954} |
| `systemdJournaldPssKb` | {'int': 954} |
| `systemdOtherPssKb` | {'int': 954} |
| `trustAnchorsPssKb` | {'int': 954} |
| `uaGovernorPssKb` | {'int': 954} |
| `unrecognizedNodeProcesses` | {'int': 954} |
| `unrecognizedNodePssKb` | {'int': 954} |
| `unrecognizedOtherPssKb` | {'int': 954} |
| `webBotAuthPssKb` | {'int': 954} |
| `websockifyPssKb` | {'int': 954} |
| `windowRouterPssKb` | {'int': 954} |
| `x11vncPssKb` | {'int': 954} |
| `xfcePanelPssKb` | {'int': 954} |
| `xfwm4PssKb` | {'int': 954} |
| `xvfbPssKb` | {'int': 954} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 191} |
| `kind` | {'str': 191} |
| `source` | {'str': 191} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=954 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
