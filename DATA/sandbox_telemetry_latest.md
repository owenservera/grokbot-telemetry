# sandbox_telemetry_parse — 2026-12-31 16:27:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4911079 lines=6994
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3169 |
| `process_role_sample` | 3169 |
| `store_fuse_start` | 644 |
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
| `chromeBrowserPssKb` | {'int': 3169} |
| `chromeGpuPssKb` | {'int': 3169} |
| `chromeOtherPssKb` | {'int': 3169} |
| `chromeProcesses` | {'int': 3169} |
| `chromeProfiles` | {'int': 3169} |
| `chromeRendererMaxPssKb` | {'int': 3169} |
| `chromeRendererPssKb` | {'int': 3169} |
| `chromeRenderers` | {'int': 3169} |
| `chromeTabs` | {'int': 3169} |
| `chromeTabsProbedProfiles` | {'int': 3169} |
| `chromeUtilityPssKb` | {'int': 3169} |
| `desktopPssKb` | {'int': 3169} |
| `hostPssKb` | {'int': 3169} |
| `initMode` | {'str': 3169} |
| `kind` | {'str': 3169} |
| `memAvailableKb` | {'int': 3169} |
| `memTotalKb` | {'int': 3169} |
| `memoryTuning` | {'bool': 3169} |
| `otherPssKb` | {'int': 3169} |
| `processes` | {'int': 3169} |
| `pssFallbackProcesses` | {'int': 3169} |
| `pssShmemKb` | {'int': 3169} |
| `shmemKb` | {'int': 3169} |
| `systemdProcesses` | {'int': 3169} |
| `systemdPssKb` | {'int': 3169} |
| `tmpfsDevShmKb` | {'int': 3169} |
| `tmpfsOtherKb` | {'int': 3169} |
| `tmpfsRunKb` | {'int': 3169} |
| `tmpfsRunUserKb` | {'int': 3169} |
| `tmpfsTailnetKb` | {'int': 3169} |
| `tmpfsTotalUsedKb` | {'int': 3169} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3169} |
| `boundedLogPssKb` | {'int': 3169} |
| `boxNodeOtherPssKb` | {'int': 3169} |
| `boxSystemPssKb` | {'int': 3169} |
| `cookiePersistPssKb` | {'int': 3169} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3169} |
| `desktopOtherPssKb` | {'int': 3169} |
| `egressTunnelPssKb` | {'int': 3169} |
| `execDaemonPrimaryPssKb` | {'int': 3169} |
| `execDaemonWindowProcesses` | {'int': 3169} |
| `execDaemonWindowPssKb` | {'int': 3169} |
| `exitWatchPssKb` | {'int': 3169} |
| `kind` | {'str': 3169} |
| `memoryTuning` | {'bool': 3169} |
| `memoryWatchPssKb` | {'int': 3169} |
| `picomPssKb` | {'int': 3169} |
| `playwrightServerPssKb` | {'int': 3169} |
| `playwrightWorkerPssKb` | {'int': 3169} |
| `sandHostPssKb` | {'int': 3169} |
| `sessionSyncPssKb` | {'int': 3169} |
| `storeFusePssKb` | {'int': 3169} |
| `supervisorPssKb` | {'int': 3169} |
| `systemdJournaldPssKb` | {'int': 3169} |
| `systemdOtherPssKb` | {'int': 3169} |
| `trustAnchorsPssKb` | {'int': 3169} |
| `uaGovernorPssKb` | {'int': 3169} |
| `unrecognizedNodeProcesses` | {'int': 3169} |
| `unrecognizedNodePssKb` | {'int': 3169} |
| `unrecognizedOtherPssKb` | {'int': 3169} |
| `webBotAuthPssKb` | {'int': 3169} |
| `websockifyPssKb` | {'int': 3169} |
| `windowRouterPssKb` | {'int': 3169} |
| `x11vncPssKb` | {'int': 3169} |
| `xfcePanelPssKb` | {'int': 3169} |
| `xfwm4PssKb` | {'int': 3169} |
| `xvfbPssKb` | {'int': 3169} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 644} |
| `kind` | {'str': 644} |
| `source` | {'str': 644} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3169 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
