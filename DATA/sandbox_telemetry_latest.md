# sandbox_telemetry_parse — 2026-12-31 01:06:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3918523 lines=5571
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2529 |
| `process_role_sample` | 2529 |
| `store_fuse_start` | 501 |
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
| `chromeBrowserPssKb` | {'int': 2529} |
| `chromeGpuPssKb` | {'int': 2529} |
| `chromeOtherPssKb` | {'int': 2529} |
| `chromeProcesses` | {'int': 2529} |
| `chromeProfiles` | {'int': 2529} |
| `chromeRendererMaxPssKb` | {'int': 2529} |
| `chromeRendererPssKb` | {'int': 2529} |
| `chromeRenderers` | {'int': 2529} |
| `chromeTabs` | {'int': 2529} |
| `chromeTabsProbedProfiles` | {'int': 2529} |
| `chromeUtilityPssKb` | {'int': 2529} |
| `desktopPssKb` | {'int': 2529} |
| `hostPssKb` | {'int': 2529} |
| `initMode` | {'str': 2529} |
| `kind` | {'str': 2529} |
| `memAvailableKb` | {'int': 2529} |
| `memTotalKb` | {'int': 2529} |
| `memoryTuning` | {'bool': 2529} |
| `otherPssKb` | {'int': 2529} |
| `processes` | {'int': 2529} |
| `pssFallbackProcesses` | {'int': 2529} |
| `pssShmemKb` | {'int': 2529} |
| `shmemKb` | {'int': 2529} |
| `systemdProcesses` | {'int': 2529} |
| `systemdPssKb` | {'int': 2529} |
| `tmpfsDevShmKb` | {'int': 2529} |
| `tmpfsOtherKb` | {'int': 2529} |
| `tmpfsRunKb` | {'int': 2529} |
| `tmpfsRunUserKb` | {'int': 2529} |
| `tmpfsTailnetKb` | {'int': 2529} |
| `tmpfsTotalUsedKb` | {'int': 2529} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2529} |
| `boundedLogPssKb` | {'int': 2529} |
| `boxNodeOtherPssKb` | {'int': 2529} |
| `boxSystemPssKb` | {'int': 2529} |
| `cookiePersistPssKb` | {'int': 2529} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2529} |
| `desktopOtherPssKb` | {'int': 2529} |
| `egressTunnelPssKb` | {'int': 2529} |
| `execDaemonPrimaryPssKb` | {'int': 2529} |
| `execDaemonWindowProcesses` | {'int': 2529} |
| `execDaemonWindowPssKb` | {'int': 2529} |
| `exitWatchPssKb` | {'int': 2529} |
| `kind` | {'str': 2529} |
| `memoryTuning` | {'bool': 2529} |
| `memoryWatchPssKb` | {'int': 2529} |
| `picomPssKb` | {'int': 2529} |
| `playwrightServerPssKb` | {'int': 2529} |
| `playwrightWorkerPssKb` | {'int': 2529} |
| `sandHostPssKb` | {'int': 2529} |
| `sessionSyncPssKb` | {'int': 2529} |
| `storeFusePssKb` | {'int': 2529} |
| `supervisorPssKb` | {'int': 2529} |
| `systemdJournaldPssKb` | {'int': 2529} |
| `systemdOtherPssKb` | {'int': 2529} |
| `trustAnchorsPssKb` | {'int': 2529} |
| `uaGovernorPssKb` | {'int': 2529} |
| `unrecognizedNodeProcesses` | {'int': 2529} |
| `unrecognizedNodePssKb` | {'int': 2529} |
| `unrecognizedOtherPssKb` | {'int': 2529} |
| `webBotAuthPssKb` | {'int': 2529} |
| `websockifyPssKb` | {'int': 2529} |
| `windowRouterPssKb` | {'int': 2529} |
| `x11vncPssKb` | {'int': 2529} |
| `xfcePanelPssKb` | {'int': 2529} |
| `xfwm4PssKb` | {'int': 2529} |
| `xvfbPssKb` | {'int': 2529} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 501} |
| `kind` | {'str': 501} |
| `source` | {'str': 501} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2529 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
