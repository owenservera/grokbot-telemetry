# sandbox_telemetry_parse — 2026-12-29 01:53:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=792393 lines=1131
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 511 |
| `process_role_sample` | 511 |
| `store_fuse_start` | 101 |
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
| `chromeBrowserPssKb` | {'int': 511} |
| `chromeGpuPssKb` | {'int': 511} |
| `chromeOtherPssKb` | {'int': 511} |
| `chromeProcesses` | {'int': 511} |
| `chromeProfiles` | {'int': 511} |
| `chromeRendererMaxPssKb` | {'int': 511} |
| `chromeRendererPssKb` | {'int': 511} |
| `chromeRenderers` | {'int': 511} |
| `chromeTabs` | {'int': 511} |
| `chromeTabsProbedProfiles` | {'int': 511} |
| `chromeUtilityPssKb` | {'int': 511} |
| `desktopPssKb` | {'int': 511} |
| `hostPssKb` | {'int': 511} |
| `initMode` | {'str': 511} |
| `kind` | {'str': 511} |
| `memAvailableKb` | {'int': 511} |
| `memTotalKb` | {'int': 511} |
| `memoryTuning` | {'bool': 511} |
| `otherPssKb` | {'int': 511} |
| `processes` | {'int': 511} |
| `pssFallbackProcesses` | {'int': 511} |
| `pssShmemKb` | {'int': 511} |
| `shmemKb` | {'int': 511} |
| `systemdProcesses` | {'int': 511} |
| `systemdPssKb` | {'int': 511} |
| `tmpfsDevShmKb` | {'int': 511} |
| `tmpfsOtherKb` | {'int': 511} |
| `tmpfsRunKb` | {'int': 511} |
| `tmpfsRunUserKb` | {'int': 511} |
| `tmpfsTailnetKb` | {'int': 511} |
| `tmpfsTotalUsedKb` | {'int': 511} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 511} |
| `boundedLogPssKb` | {'int': 511} |
| `boxNodeOtherPssKb` | {'int': 511} |
| `boxSystemPssKb` | {'int': 511} |
| `cookiePersistPssKb` | {'int': 511} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 511} |
| `desktopOtherPssKb` | {'int': 511} |
| `egressTunnelPssKb` | {'int': 511} |
| `execDaemonPrimaryPssKb` | {'int': 511} |
| `execDaemonWindowProcesses` | {'int': 511} |
| `execDaemonWindowPssKb` | {'int': 511} |
| `exitWatchPssKb` | {'int': 511} |
| `kind` | {'str': 511} |
| `memoryTuning` | {'bool': 511} |
| `memoryWatchPssKb` | {'int': 511} |
| `picomPssKb` | {'int': 511} |
| `playwrightServerPssKb` | {'int': 511} |
| `playwrightWorkerPssKb` | {'int': 511} |
| `sandHostPssKb` | {'int': 511} |
| `sessionSyncPssKb` | {'int': 511} |
| `storeFusePssKb` | {'int': 511} |
| `supervisorPssKb` | {'int': 511} |
| `systemdJournaldPssKb` | {'int': 511} |
| `systemdOtherPssKb` | {'int': 511} |
| `trustAnchorsPssKb` | {'int': 511} |
| `uaGovernorPssKb` | {'int': 511} |
| `unrecognizedNodeProcesses` | {'int': 511} |
| `unrecognizedNodePssKb` | {'int': 511} |
| `unrecognizedOtherPssKb` | {'int': 511} |
| `webBotAuthPssKb` | {'int': 511} |
| `websockifyPssKb` | {'int': 511} |
| `windowRouterPssKb` | {'int': 511} |
| `x11vncPssKb` | {'int': 511} |
| `xfcePanelPssKb` | {'int': 511} |
| `xfwm4PssKb` | {'int': 511} |
| `xvfbPssKb` | {'int': 511} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 101} |
| `kind` | {'str': 101} |
| `source` | {'str': 101} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=511 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
