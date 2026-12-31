# sandbox_telemetry_parse — 2026-12-31 16:56:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4942155 lines=7039
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3189 |
| `process_role_sample` | 3189 |
| `store_fuse_start` | 649 |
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
| `chromeBrowserPssKb` | {'int': 3189} |
| `chromeGpuPssKb` | {'int': 3189} |
| `chromeOtherPssKb` | {'int': 3189} |
| `chromeProcesses` | {'int': 3189} |
| `chromeProfiles` | {'int': 3189} |
| `chromeRendererMaxPssKb` | {'int': 3189} |
| `chromeRendererPssKb` | {'int': 3189} |
| `chromeRenderers` | {'int': 3189} |
| `chromeTabs` | {'int': 3189} |
| `chromeTabsProbedProfiles` | {'int': 3189} |
| `chromeUtilityPssKb` | {'int': 3189} |
| `desktopPssKb` | {'int': 3189} |
| `hostPssKb` | {'int': 3189} |
| `initMode` | {'str': 3189} |
| `kind` | {'str': 3189} |
| `memAvailableKb` | {'int': 3189} |
| `memTotalKb` | {'int': 3189} |
| `memoryTuning` | {'bool': 3189} |
| `otherPssKb` | {'int': 3189} |
| `processes` | {'int': 3189} |
| `pssFallbackProcesses` | {'int': 3189} |
| `pssShmemKb` | {'int': 3189} |
| `shmemKb` | {'int': 3189} |
| `systemdProcesses` | {'int': 3189} |
| `systemdPssKb` | {'int': 3189} |
| `tmpfsDevShmKb` | {'int': 3189} |
| `tmpfsOtherKb` | {'int': 3189} |
| `tmpfsRunKb` | {'int': 3189} |
| `tmpfsRunUserKb` | {'int': 3189} |
| `tmpfsTailnetKb` | {'int': 3189} |
| `tmpfsTotalUsedKb` | {'int': 3189} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3189} |
| `boundedLogPssKb` | {'int': 3189} |
| `boxNodeOtherPssKb` | {'int': 3189} |
| `boxSystemPssKb` | {'int': 3189} |
| `cookiePersistPssKb` | {'int': 3189} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3189} |
| `desktopOtherPssKb` | {'int': 3189} |
| `egressTunnelPssKb` | {'int': 3189} |
| `execDaemonPrimaryPssKb` | {'int': 3189} |
| `execDaemonWindowProcesses` | {'int': 3189} |
| `execDaemonWindowPssKb` | {'int': 3189} |
| `exitWatchPssKb` | {'int': 3189} |
| `kind` | {'str': 3189} |
| `memoryTuning` | {'bool': 3189} |
| `memoryWatchPssKb` | {'int': 3189} |
| `picomPssKb` | {'int': 3189} |
| `playwrightServerPssKb` | {'int': 3189} |
| `playwrightWorkerPssKb` | {'int': 3189} |
| `sandHostPssKb` | {'int': 3189} |
| `sessionSyncPssKb` | {'int': 3189} |
| `storeFusePssKb` | {'int': 3189} |
| `supervisorPssKb` | {'int': 3189} |
| `systemdJournaldPssKb` | {'int': 3189} |
| `systemdOtherPssKb` | {'int': 3189} |
| `trustAnchorsPssKb` | {'int': 3189} |
| `uaGovernorPssKb` | {'int': 3189} |
| `unrecognizedNodeProcesses` | {'int': 3189} |
| `unrecognizedNodePssKb` | {'int': 3189} |
| `unrecognizedOtherPssKb` | {'int': 3189} |
| `webBotAuthPssKb` | {'int': 3189} |
| `websockifyPssKb` | {'int': 3189} |
| `windowRouterPssKb` | {'int': 3189} |
| `x11vncPssKb` | {'int': 3189} |
| `xfcePanelPssKb` | {'int': 3189} |
| `xfwm4PssKb` | {'int': 3189} |
| `xvfbPssKb` | {'int': 3189} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 649} |
| `kind` | {'str': 649} |
| `source` | {'str': 649} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3189 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
