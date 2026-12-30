# sandbox_telemetry_parse — 2026-12-30 19:33:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3544785 lines=5037
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2288 |
| `process_role_sample` | 2288 |
| `store_fuse_start` | 453 |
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
| `chromeBrowserPssKb` | {'int': 2288} |
| `chromeGpuPssKb` | {'int': 2288} |
| `chromeOtherPssKb` | {'int': 2288} |
| `chromeProcesses` | {'int': 2288} |
| `chromeProfiles` | {'int': 2288} |
| `chromeRendererMaxPssKb` | {'int': 2288} |
| `chromeRendererPssKb` | {'int': 2288} |
| `chromeRenderers` | {'int': 2288} |
| `chromeTabs` | {'int': 2288} |
| `chromeTabsProbedProfiles` | {'int': 2288} |
| `chromeUtilityPssKb` | {'int': 2288} |
| `desktopPssKb` | {'int': 2288} |
| `hostPssKb` | {'int': 2288} |
| `initMode` | {'str': 2288} |
| `kind` | {'str': 2288} |
| `memAvailableKb` | {'int': 2288} |
| `memTotalKb` | {'int': 2288} |
| `memoryTuning` | {'bool': 2288} |
| `otherPssKb` | {'int': 2288} |
| `processes` | {'int': 2288} |
| `pssFallbackProcesses` | {'int': 2288} |
| `pssShmemKb` | {'int': 2288} |
| `shmemKb` | {'int': 2288} |
| `systemdProcesses` | {'int': 2288} |
| `systemdPssKb` | {'int': 2288} |
| `tmpfsDevShmKb` | {'int': 2288} |
| `tmpfsOtherKb` | {'int': 2288} |
| `tmpfsRunKb` | {'int': 2288} |
| `tmpfsRunUserKb` | {'int': 2288} |
| `tmpfsTailnetKb` | {'int': 2288} |
| `tmpfsTotalUsedKb` | {'int': 2288} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2288} |
| `boundedLogPssKb` | {'int': 2288} |
| `boxNodeOtherPssKb` | {'int': 2288} |
| `boxSystemPssKb` | {'int': 2288} |
| `cookiePersistPssKb` | {'int': 2288} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2288} |
| `desktopOtherPssKb` | {'int': 2288} |
| `egressTunnelPssKb` | {'int': 2288} |
| `execDaemonPrimaryPssKb` | {'int': 2288} |
| `execDaemonWindowProcesses` | {'int': 2288} |
| `execDaemonWindowPssKb` | {'int': 2288} |
| `exitWatchPssKb` | {'int': 2288} |
| `kind` | {'str': 2288} |
| `memoryTuning` | {'bool': 2288} |
| `memoryWatchPssKb` | {'int': 2288} |
| `picomPssKb` | {'int': 2288} |
| `playwrightServerPssKb` | {'int': 2288} |
| `playwrightWorkerPssKb` | {'int': 2288} |
| `sandHostPssKb` | {'int': 2288} |
| `sessionSyncPssKb` | {'int': 2288} |
| `storeFusePssKb` | {'int': 2288} |
| `supervisorPssKb` | {'int': 2288} |
| `systemdJournaldPssKb` | {'int': 2288} |
| `systemdOtherPssKb` | {'int': 2288} |
| `trustAnchorsPssKb` | {'int': 2288} |
| `uaGovernorPssKb` | {'int': 2288} |
| `unrecognizedNodeProcesses` | {'int': 2288} |
| `unrecognizedNodePssKb` | {'int': 2288} |
| `unrecognizedOtherPssKb` | {'int': 2288} |
| `webBotAuthPssKb` | {'int': 2288} |
| `websockifyPssKb` | {'int': 2288} |
| `windowRouterPssKb` | {'int': 2288} |
| `x11vncPssKb` | {'int': 2288} |
| `xfcePanelPssKb` | {'int': 2288} |
| `xfwm4PssKb` | {'int': 2288} |
| `xvfbPssKb` | {'int': 2288} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 453} |
| `kind` | {'str': 453} |
| `source` | {'str': 453} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2288 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
