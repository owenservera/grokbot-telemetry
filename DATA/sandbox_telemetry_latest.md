# sandbox_telemetry_parse — 2026-12-31 15:17:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4835115 lines=6885
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3120 |
| `process_role_sample` | 3120 |
| `store_fuse_start` | 633 |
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
| `chromeBrowserPssKb` | {'int': 3120} |
| `chromeGpuPssKb` | {'int': 3120} |
| `chromeOtherPssKb` | {'int': 3120} |
| `chromeProcesses` | {'int': 3120} |
| `chromeProfiles` | {'int': 3120} |
| `chromeRendererMaxPssKb` | {'int': 3120} |
| `chromeRendererPssKb` | {'int': 3120} |
| `chromeRenderers` | {'int': 3120} |
| `chromeTabs` | {'int': 3120} |
| `chromeTabsProbedProfiles` | {'int': 3120} |
| `chromeUtilityPssKb` | {'int': 3120} |
| `desktopPssKb` | {'int': 3120} |
| `hostPssKb` | {'int': 3120} |
| `initMode` | {'str': 3120} |
| `kind` | {'str': 3120} |
| `memAvailableKb` | {'int': 3120} |
| `memTotalKb` | {'int': 3120} |
| `memoryTuning` | {'bool': 3120} |
| `otherPssKb` | {'int': 3120} |
| `processes` | {'int': 3120} |
| `pssFallbackProcesses` | {'int': 3120} |
| `pssShmemKb` | {'int': 3120} |
| `shmemKb` | {'int': 3120} |
| `systemdProcesses` | {'int': 3120} |
| `systemdPssKb` | {'int': 3120} |
| `tmpfsDevShmKb` | {'int': 3120} |
| `tmpfsOtherKb` | {'int': 3120} |
| `tmpfsRunKb` | {'int': 3120} |
| `tmpfsRunUserKb` | {'int': 3120} |
| `tmpfsTailnetKb` | {'int': 3120} |
| `tmpfsTotalUsedKb` | {'int': 3120} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3120} |
| `boundedLogPssKb` | {'int': 3120} |
| `boxNodeOtherPssKb` | {'int': 3120} |
| `boxSystemPssKb` | {'int': 3120} |
| `cookiePersistPssKb` | {'int': 3120} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3120} |
| `desktopOtherPssKb` | {'int': 3120} |
| `egressTunnelPssKb` | {'int': 3120} |
| `execDaemonPrimaryPssKb` | {'int': 3120} |
| `execDaemonWindowProcesses` | {'int': 3120} |
| `execDaemonWindowPssKb` | {'int': 3120} |
| `exitWatchPssKb` | {'int': 3120} |
| `kind` | {'str': 3120} |
| `memoryTuning` | {'bool': 3120} |
| `memoryWatchPssKb` | {'int': 3120} |
| `picomPssKb` | {'int': 3120} |
| `playwrightServerPssKb` | {'int': 3120} |
| `playwrightWorkerPssKb` | {'int': 3120} |
| `sandHostPssKb` | {'int': 3120} |
| `sessionSyncPssKb` | {'int': 3120} |
| `storeFusePssKb` | {'int': 3120} |
| `supervisorPssKb` | {'int': 3120} |
| `systemdJournaldPssKb` | {'int': 3120} |
| `systemdOtherPssKb` | {'int': 3120} |
| `trustAnchorsPssKb` | {'int': 3120} |
| `uaGovernorPssKb` | {'int': 3120} |
| `unrecognizedNodeProcesses` | {'int': 3120} |
| `unrecognizedNodePssKb` | {'int': 3120} |
| `unrecognizedOtherPssKb` | {'int': 3120} |
| `webBotAuthPssKb` | {'int': 3120} |
| `websockifyPssKb` | {'int': 3120} |
| `windowRouterPssKb` | {'int': 3120} |
| `x11vncPssKb` | {'int': 3120} |
| `xfcePanelPssKb` | {'int': 3120} |
| `xfwm4PssKb` | {'int': 3120} |
| `xvfbPssKb` | {'int': 3120} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 633} |
| `kind` | {'str': 633} |
| `source` | {'str': 633} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3120 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
