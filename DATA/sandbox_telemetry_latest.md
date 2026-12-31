# sandbox_telemetry_parse — 2026-12-31 20:41:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5163159 lines=7365
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3331 |
| `process_role_sample` | 3331 |
| `store_fuse_start` | 691 |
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
| `chromeBrowserPssKb` | {'int': 3331} |
| `chromeGpuPssKb` | {'int': 3331} |
| `chromeOtherPssKb` | {'int': 3331} |
| `chromeProcesses` | {'int': 3331} |
| `chromeProfiles` | {'int': 3331} |
| `chromeRendererMaxPssKb` | {'int': 3331} |
| `chromeRendererPssKb` | {'int': 3331} |
| `chromeRenderers` | {'int': 3331} |
| `chromeTabs` | {'int': 3331} |
| `chromeTabsProbedProfiles` | {'int': 3331} |
| `chromeUtilityPssKb` | {'int': 3331} |
| `desktopPssKb` | {'int': 3331} |
| `hostPssKb` | {'int': 3331} |
| `initMode` | {'str': 3331} |
| `kind` | {'str': 3331} |
| `memAvailableKb` | {'int': 3331} |
| `memTotalKb` | {'int': 3331} |
| `memoryTuning` | {'bool': 3331} |
| `otherPssKb` | {'int': 3331} |
| `processes` | {'int': 3331} |
| `pssFallbackProcesses` | {'int': 3331} |
| `pssShmemKb` | {'int': 3331} |
| `shmemKb` | {'int': 3331} |
| `systemdProcesses` | {'int': 3331} |
| `systemdPssKb` | {'int': 3331} |
| `tmpfsDevShmKb` | {'int': 3331} |
| `tmpfsOtherKb` | {'int': 3331} |
| `tmpfsRunKb` | {'int': 3331} |
| `tmpfsRunUserKb` | {'int': 3331} |
| `tmpfsTailnetKb` | {'int': 3331} |
| `tmpfsTotalUsedKb` | {'int': 3331} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3331} |
| `boundedLogPssKb` | {'int': 3331} |
| `boxNodeOtherPssKb` | {'int': 3331} |
| `boxSystemPssKb` | {'int': 3331} |
| `cookiePersistPssKb` | {'int': 3331} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3331} |
| `desktopOtherPssKb` | {'int': 3331} |
| `egressTunnelPssKb` | {'int': 3331} |
| `execDaemonPrimaryPssKb` | {'int': 3331} |
| `execDaemonWindowProcesses` | {'int': 3331} |
| `execDaemonWindowPssKb` | {'int': 3331} |
| `exitWatchPssKb` | {'int': 3331} |
| `kind` | {'str': 3331} |
| `memoryTuning` | {'bool': 3331} |
| `memoryWatchPssKb` | {'int': 3331} |
| `picomPssKb` | {'int': 3331} |
| `playwrightServerPssKb` | {'int': 3331} |
| `playwrightWorkerPssKb` | {'int': 3331} |
| `sandHostPssKb` | {'int': 3331} |
| `sessionSyncPssKb` | {'int': 3331} |
| `storeFusePssKb` | {'int': 3331} |
| `supervisorPssKb` | {'int': 3331} |
| `systemdJournaldPssKb` | {'int': 3331} |
| `systemdOtherPssKb` | {'int': 3331} |
| `trustAnchorsPssKb` | {'int': 3331} |
| `uaGovernorPssKb` | {'int': 3331} |
| `unrecognizedNodeProcesses` | {'int': 3331} |
| `unrecognizedNodePssKb` | {'int': 3331} |
| `unrecognizedOtherPssKb` | {'int': 3331} |
| `webBotAuthPssKb` | {'int': 3331} |
| `websockifyPssKb` | {'int': 3331} |
| `windowRouterPssKb` | {'int': 3331} |
| `x11vncPssKb` | {'int': 3331} |
| `xfcePanelPssKb` | {'int': 3331} |
| `xfwm4PssKb` | {'int': 3331} |
| `xvfbPssKb` | {'int': 3331} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 691} |
| `kind` | {'str': 691} |
| `source` | {'str': 691} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3331 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
