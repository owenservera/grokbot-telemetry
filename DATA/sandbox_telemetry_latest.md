# sandbox_telemetry_parse — 2026-12-30 14:11:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3203691 lines=4549
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2068 |
| `process_role_sample` | 2068 |
| `store_fuse_start` | 405 |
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
| `chromeBrowserPssKb` | {'int': 2068} |
| `chromeGpuPssKb` | {'int': 2068} |
| `chromeOtherPssKb` | {'int': 2068} |
| `chromeProcesses` | {'int': 2068} |
| `chromeProfiles` | {'int': 2068} |
| `chromeRendererMaxPssKb` | {'int': 2068} |
| `chromeRendererPssKb` | {'int': 2068} |
| `chromeRenderers` | {'int': 2068} |
| `chromeTabs` | {'int': 2068} |
| `chromeTabsProbedProfiles` | {'int': 2068} |
| `chromeUtilityPssKb` | {'int': 2068} |
| `desktopPssKb` | {'int': 2068} |
| `hostPssKb` | {'int': 2068} |
| `initMode` | {'str': 2068} |
| `kind` | {'str': 2068} |
| `memAvailableKb` | {'int': 2068} |
| `memTotalKb` | {'int': 2068} |
| `memoryTuning` | {'bool': 2068} |
| `otherPssKb` | {'int': 2068} |
| `processes` | {'int': 2068} |
| `pssFallbackProcesses` | {'int': 2068} |
| `pssShmemKb` | {'int': 2068} |
| `shmemKb` | {'int': 2068} |
| `systemdProcesses` | {'int': 2068} |
| `systemdPssKb` | {'int': 2068} |
| `tmpfsDevShmKb` | {'int': 2068} |
| `tmpfsOtherKb` | {'int': 2068} |
| `tmpfsRunKb` | {'int': 2068} |
| `tmpfsRunUserKb` | {'int': 2068} |
| `tmpfsTailnetKb` | {'int': 2068} |
| `tmpfsTotalUsedKb` | {'int': 2068} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2068} |
| `boundedLogPssKb` | {'int': 2068} |
| `boxNodeOtherPssKb` | {'int': 2068} |
| `boxSystemPssKb` | {'int': 2068} |
| `cookiePersistPssKb` | {'int': 2068} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2068} |
| `desktopOtherPssKb` | {'int': 2068} |
| `egressTunnelPssKb` | {'int': 2068} |
| `execDaemonPrimaryPssKb` | {'int': 2068} |
| `execDaemonWindowProcesses` | {'int': 2068} |
| `execDaemonWindowPssKb` | {'int': 2068} |
| `exitWatchPssKb` | {'int': 2068} |
| `kind` | {'str': 2068} |
| `memoryTuning` | {'bool': 2068} |
| `memoryWatchPssKb` | {'int': 2068} |
| `picomPssKb` | {'int': 2068} |
| `playwrightServerPssKb` | {'int': 2068} |
| `playwrightWorkerPssKb` | {'int': 2068} |
| `sandHostPssKb` | {'int': 2068} |
| `sessionSyncPssKb` | {'int': 2068} |
| `storeFusePssKb` | {'int': 2068} |
| `supervisorPssKb` | {'int': 2068} |
| `systemdJournaldPssKb` | {'int': 2068} |
| `systemdOtherPssKb` | {'int': 2068} |
| `trustAnchorsPssKb` | {'int': 2068} |
| `uaGovernorPssKb` | {'int': 2068} |
| `unrecognizedNodeProcesses` | {'int': 2068} |
| `unrecognizedNodePssKb` | {'int': 2068} |
| `unrecognizedOtherPssKb` | {'int': 2068} |
| `webBotAuthPssKb` | {'int': 2068} |
| `websockifyPssKb` | {'int': 2068} |
| `windowRouterPssKb` | {'int': 2068} |
| `x11vncPssKb` | {'int': 2068} |
| `xfcePanelPssKb` | {'int': 2068} |
| `xfwm4PssKb` | {'int': 2068} |
| `xvfbPssKb` | {'int': 2068} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 405} |
| `kind` | {'str': 405} |
| `source` | {'str': 405} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2068 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
