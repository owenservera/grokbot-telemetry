# sandbox_telemetry_parse — 2026-12-29 17:54:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1845514 lines=2627
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1191 |
| `process_role_sample` | 1191 |
| `store_fuse_start` | 237 |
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
| `chromeBrowserPssKb` | {'int': 1191} |
| `chromeGpuPssKb` | {'int': 1191} |
| `chromeOtherPssKb` | {'int': 1191} |
| `chromeProcesses` | {'int': 1191} |
| `chromeProfiles` | {'int': 1191} |
| `chromeRendererMaxPssKb` | {'int': 1191} |
| `chromeRendererPssKb` | {'int': 1191} |
| `chromeRenderers` | {'int': 1191} |
| `chromeTabs` | {'int': 1191} |
| `chromeTabsProbedProfiles` | {'int': 1191} |
| `chromeUtilityPssKb` | {'int': 1191} |
| `desktopPssKb` | {'int': 1191} |
| `hostPssKb` | {'int': 1191} |
| `initMode` | {'str': 1191} |
| `kind` | {'str': 1191} |
| `memAvailableKb` | {'int': 1191} |
| `memTotalKb` | {'int': 1191} |
| `memoryTuning` | {'bool': 1191} |
| `otherPssKb` | {'int': 1191} |
| `processes` | {'int': 1191} |
| `pssFallbackProcesses` | {'int': 1191} |
| `pssShmemKb` | {'int': 1191} |
| `shmemKb` | {'int': 1191} |
| `systemdProcesses` | {'int': 1191} |
| `systemdPssKb` | {'int': 1191} |
| `tmpfsDevShmKb` | {'int': 1191} |
| `tmpfsOtherKb` | {'int': 1191} |
| `tmpfsRunKb` | {'int': 1191} |
| `tmpfsRunUserKb` | {'int': 1191} |
| `tmpfsTailnetKb` | {'int': 1191} |
| `tmpfsTotalUsedKb` | {'int': 1191} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1191} |
| `boundedLogPssKb` | {'int': 1191} |
| `boxNodeOtherPssKb` | {'int': 1191} |
| `boxSystemPssKb` | {'int': 1191} |
| `cookiePersistPssKb` | {'int': 1191} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1191} |
| `desktopOtherPssKb` | {'int': 1191} |
| `egressTunnelPssKb` | {'int': 1191} |
| `execDaemonPrimaryPssKb` | {'int': 1191} |
| `execDaemonWindowProcesses` | {'int': 1191} |
| `execDaemonWindowPssKb` | {'int': 1191} |
| `exitWatchPssKb` | {'int': 1191} |
| `kind` | {'str': 1191} |
| `memoryTuning` | {'bool': 1191} |
| `memoryWatchPssKb` | {'int': 1191} |
| `picomPssKb` | {'int': 1191} |
| `playwrightServerPssKb` | {'int': 1191} |
| `playwrightWorkerPssKb` | {'int': 1191} |
| `sandHostPssKb` | {'int': 1191} |
| `sessionSyncPssKb` | {'int': 1191} |
| `storeFusePssKb` | {'int': 1191} |
| `supervisorPssKb` | {'int': 1191} |
| `systemdJournaldPssKb` | {'int': 1191} |
| `systemdOtherPssKb` | {'int': 1191} |
| `trustAnchorsPssKb` | {'int': 1191} |
| `uaGovernorPssKb` | {'int': 1191} |
| `unrecognizedNodeProcesses` | {'int': 1191} |
| `unrecognizedNodePssKb` | {'int': 1191} |
| `unrecognizedOtherPssKb` | {'int': 1191} |
| `webBotAuthPssKb` | {'int': 1191} |
| `websockifyPssKb` | {'int': 1191} |
| `windowRouterPssKb` | {'int': 1191} |
| `x11vncPssKb` | {'int': 1191} |
| `xfcePanelPssKb` | {'int': 1191} |
| `xfwm4PssKb` | {'int': 1191} |
| `xvfbPssKb` | {'int': 1191} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 237} |
| `kind` | {'str': 237} |
| `source` | {'str': 237} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1191 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
