# sandbox_telemetry_parse — 2026-12-31 21:59:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5246955 lines=7486
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3385 |
| `process_role_sample` | 3385 |
| `store_fuse_start` | 704 |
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
| `chromeBrowserPssKb` | {'int': 3385} |
| `chromeGpuPssKb` | {'int': 3385} |
| `chromeOtherPssKb` | {'int': 3385} |
| `chromeProcesses` | {'int': 3385} |
| `chromeProfiles` | {'int': 3385} |
| `chromeRendererMaxPssKb` | {'int': 3385} |
| `chromeRendererPssKb` | {'int': 3385} |
| `chromeRenderers` | {'int': 3385} |
| `chromeTabs` | {'int': 3385} |
| `chromeTabsProbedProfiles` | {'int': 3385} |
| `chromeUtilityPssKb` | {'int': 3385} |
| `desktopPssKb` | {'int': 3385} |
| `hostPssKb` | {'int': 3385} |
| `initMode` | {'str': 3385} |
| `kind` | {'str': 3385} |
| `memAvailableKb` | {'int': 3385} |
| `memTotalKb` | {'int': 3385} |
| `memoryTuning` | {'bool': 3385} |
| `otherPssKb` | {'int': 3385} |
| `processes` | {'int': 3385} |
| `pssFallbackProcesses` | {'int': 3385} |
| `pssShmemKb` | {'int': 3385} |
| `shmemKb` | {'int': 3385} |
| `systemdProcesses` | {'int': 3385} |
| `systemdPssKb` | {'int': 3385} |
| `tmpfsDevShmKb` | {'int': 3385} |
| `tmpfsOtherKb` | {'int': 3385} |
| `tmpfsRunKb` | {'int': 3385} |
| `tmpfsRunUserKb` | {'int': 3385} |
| `tmpfsTailnetKb` | {'int': 3385} |
| `tmpfsTotalUsedKb` | {'int': 3385} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3385} |
| `boundedLogPssKb` | {'int': 3385} |
| `boxNodeOtherPssKb` | {'int': 3385} |
| `boxSystemPssKb` | {'int': 3385} |
| `cookiePersistPssKb` | {'int': 3385} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3385} |
| `desktopOtherPssKb` | {'int': 3385} |
| `egressTunnelPssKb` | {'int': 3385} |
| `execDaemonPrimaryPssKb` | {'int': 3385} |
| `execDaemonWindowProcesses` | {'int': 3385} |
| `execDaemonWindowPssKb` | {'int': 3385} |
| `exitWatchPssKb` | {'int': 3385} |
| `kind` | {'str': 3385} |
| `memoryTuning` | {'bool': 3385} |
| `memoryWatchPssKb` | {'int': 3385} |
| `picomPssKb` | {'int': 3385} |
| `playwrightServerPssKb` | {'int': 3385} |
| `playwrightWorkerPssKb` | {'int': 3385} |
| `sandHostPssKb` | {'int': 3385} |
| `sessionSyncPssKb` | {'int': 3385} |
| `storeFusePssKb` | {'int': 3385} |
| `supervisorPssKb` | {'int': 3385} |
| `systemdJournaldPssKb` | {'int': 3385} |
| `systemdOtherPssKb` | {'int': 3385} |
| `trustAnchorsPssKb` | {'int': 3385} |
| `uaGovernorPssKb` | {'int': 3385} |
| `unrecognizedNodeProcesses` | {'int': 3385} |
| `unrecognizedNodePssKb` | {'int': 3385} |
| `unrecognizedOtherPssKb` | {'int': 3385} |
| `webBotAuthPssKb` | {'int': 3385} |
| `websockifyPssKb` | {'int': 3385} |
| `windowRouterPssKb` | {'int': 3385} |
| `x11vncPssKb` | {'int': 3385} |
| `xfcePanelPssKb` | {'int': 3385} |
| `xfwm4PssKb` | {'int': 3385} |
| `xvfbPssKb` | {'int': 3385} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 704} |
| `kind` | {'str': 704} |
| `source` | {'str': 704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3385 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
