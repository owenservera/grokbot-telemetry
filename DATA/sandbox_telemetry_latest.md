# sandbox_telemetry_parse — 2026-12-31 21:14:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5197267 lines=7414
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3353 |
| `process_role_sample` | 3353 |
| `store_fuse_start` | 696 |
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
| `chromeBrowserPssKb` | {'int': 3353} |
| `chromeGpuPssKb` | {'int': 3353} |
| `chromeOtherPssKb` | {'int': 3353} |
| `chromeProcesses` | {'int': 3353} |
| `chromeProfiles` | {'int': 3353} |
| `chromeRendererMaxPssKb` | {'int': 3353} |
| `chromeRendererPssKb` | {'int': 3353} |
| `chromeRenderers` | {'int': 3353} |
| `chromeTabs` | {'int': 3353} |
| `chromeTabsProbedProfiles` | {'int': 3353} |
| `chromeUtilityPssKb` | {'int': 3353} |
| `desktopPssKb` | {'int': 3353} |
| `hostPssKb` | {'int': 3353} |
| `initMode` | {'str': 3353} |
| `kind` | {'str': 3353} |
| `memAvailableKb` | {'int': 3353} |
| `memTotalKb` | {'int': 3353} |
| `memoryTuning` | {'bool': 3353} |
| `otherPssKb` | {'int': 3353} |
| `processes` | {'int': 3353} |
| `pssFallbackProcesses` | {'int': 3353} |
| `pssShmemKb` | {'int': 3353} |
| `shmemKb` | {'int': 3353} |
| `systemdProcesses` | {'int': 3353} |
| `systemdPssKb` | {'int': 3353} |
| `tmpfsDevShmKb` | {'int': 3353} |
| `tmpfsOtherKb` | {'int': 3353} |
| `tmpfsRunKb` | {'int': 3353} |
| `tmpfsRunUserKb` | {'int': 3353} |
| `tmpfsTailnetKb` | {'int': 3353} |
| `tmpfsTotalUsedKb` | {'int': 3353} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3353} |
| `boundedLogPssKb` | {'int': 3353} |
| `boxNodeOtherPssKb` | {'int': 3353} |
| `boxSystemPssKb` | {'int': 3353} |
| `cookiePersistPssKb` | {'int': 3353} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3353} |
| `desktopOtherPssKb` | {'int': 3353} |
| `egressTunnelPssKb` | {'int': 3353} |
| `execDaemonPrimaryPssKb` | {'int': 3353} |
| `execDaemonWindowProcesses` | {'int': 3353} |
| `execDaemonWindowPssKb` | {'int': 3353} |
| `exitWatchPssKb` | {'int': 3353} |
| `kind` | {'str': 3353} |
| `memoryTuning` | {'bool': 3353} |
| `memoryWatchPssKb` | {'int': 3353} |
| `picomPssKb` | {'int': 3353} |
| `playwrightServerPssKb` | {'int': 3353} |
| `playwrightWorkerPssKb` | {'int': 3353} |
| `sandHostPssKb` | {'int': 3353} |
| `sessionSyncPssKb` | {'int': 3353} |
| `storeFusePssKb` | {'int': 3353} |
| `supervisorPssKb` | {'int': 3353} |
| `systemdJournaldPssKb` | {'int': 3353} |
| `systemdOtherPssKb` | {'int': 3353} |
| `trustAnchorsPssKb` | {'int': 3353} |
| `uaGovernorPssKb` | {'int': 3353} |
| `unrecognizedNodeProcesses` | {'int': 3353} |
| `unrecognizedNodePssKb` | {'int': 3353} |
| `unrecognizedOtherPssKb` | {'int': 3353} |
| `webBotAuthPssKb` | {'int': 3353} |
| `websockifyPssKb` | {'int': 3353} |
| `windowRouterPssKb` | {'int': 3353} |
| `x11vncPssKb` | {'int': 3353} |
| `xfcePanelPssKb` | {'int': 3353} |
| `xfwm4PssKb` | {'int': 3353} |
| `xvfbPssKb` | {'int': 3353} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 696} |
| `kind` | {'str': 696} |
| `source` | {'str': 696} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3353 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
