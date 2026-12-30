# sandbox_telemetry_parse — 2026-12-30 22:21:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3744800 lines=5322
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2417 |
| `process_role_sample` | 2417 |
| `store_fuse_start` | 476 |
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
| `chromeBrowserPssKb` | {'int': 2417} |
| `chromeGpuPssKb` | {'int': 2417} |
| `chromeOtherPssKb` | {'int': 2417} |
| `chromeProcesses` | {'int': 2417} |
| `chromeProfiles` | {'int': 2417} |
| `chromeRendererMaxPssKb` | {'int': 2417} |
| `chromeRendererPssKb` | {'int': 2417} |
| `chromeRenderers` | {'int': 2417} |
| `chromeTabs` | {'int': 2417} |
| `chromeTabsProbedProfiles` | {'int': 2417} |
| `chromeUtilityPssKb` | {'int': 2417} |
| `desktopPssKb` | {'int': 2417} |
| `hostPssKb` | {'int': 2417} |
| `initMode` | {'str': 2417} |
| `kind` | {'str': 2417} |
| `memAvailableKb` | {'int': 2417} |
| `memTotalKb` | {'int': 2417} |
| `memoryTuning` | {'bool': 2417} |
| `otherPssKb` | {'int': 2417} |
| `processes` | {'int': 2417} |
| `pssFallbackProcesses` | {'int': 2417} |
| `pssShmemKb` | {'int': 2417} |
| `shmemKb` | {'int': 2417} |
| `systemdProcesses` | {'int': 2417} |
| `systemdPssKb` | {'int': 2417} |
| `tmpfsDevShmKb` | {'int': 2417} |
| `tmpfsOtherKb` | {'int': 2417} |
| `tmpfsRunKb` | {'int': 2417} |
| `tmpfsRunUserKb` | {'int': 2417} |
| `tmpfsTailnetKb` | {'int': 2417} |
| `tmpfsTotalUsedKb` | {'int': 2417} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2417} |
| `boundedLogPssKb` | {'int': 2417} |
| `boxNodeOtherPssKb` | {'int': 2417} |
| `boxSystemPssKb` | {'int': 2417} |
| `cookiePersistPssKb` | {'int': 2417} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2417} |
| `desktopOtherPssKb` | {'int': 2417} |
| `egressTunnelPssKb` | {'int': 2417} |
| `execDaemonPrimaryPssKb` | {'int': 2417} |
| `execDaemonWindowProcesses` | {'int': 2417} |
| `execDaemonWindowPssKb` | {'int': 2417} |
| `exitWatchPssKb` | {'int': 2417} |
| `kind` | {'str': 2417} |
| `memoryTuning` | {'bool': 2417} |
| `memoryWatchPssKb` | {'int': 2417} |
| `picomPssKb` | {'int': 2417} |
| `playwrightServerPssKb` | {'int': 2417} |
| `playwrightWorkerPssKb` | {'int': 2417} |
| `sandHostPssKb` | {'int': 2417} |
| `sessionSyncPssKb` | {'int': 2417} |
| `storeFusePssKb` | {'int': 2417} |
| `supervisorPssKb` | {'int': 2417} |
| `systemdJournaldPssKb` | {'int': 2417} |
| `systemdOtherPssKb` | {'int': 2417} |
| `trustAnchorsPssKb` | {'int': 2417} |
| `uaGovernorPssKb` | {'int': 2417} |
| `unrecognizedNodeProcesses` | {'int': 2417} |
| `unrecognizedNodePssKb` | {'int': 2417} |
| `unrecognizedOtherPssKb` | {'int': 2417} |
| `webBotAuthPssKb` | {'int': 2417} |
| `websockifyPssKb` | {'int': 2417} |
| `windowRouterPssKb` | {'int': 2417} |
| `x11vncPssKb` | {'int': 2417} |
| `xfcePanelPssKb` | {'int': 2417} |
| `xfwm4PssKb` | {'int': 2417} |
| `xvfbPssKb` | {'int': 2417} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 476} |
| `kind` | {'str': 476} |
| `source` | {'str': 476} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2417 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
