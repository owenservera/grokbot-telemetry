# sandbox_telemetry_parse — 2026-12-31 06:59:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4299893 lines=6116
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2775 |
| `process_role_sample` | 2775 |
| `store_fuse_start` | 554 |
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
| `chromeBrowserPssKb` | {'int': 2775} |
| `chromeGpuPssKb` | {'int': 2775} |
| `chromeOtherPssKb` | {'int': 2775} |
| `chromeProcesses` | {'int': 2775} |
| `chromeProfiles` | {'int': 2775} |
| `chromeRendererMaxPssKb` | {'int': 2775} |
| `chromeRendererPssKb` | {'int': 2775} |
| `chromeRenderers` | {'int': 2775} |
| `chromeTabs` | {'int': 2775} |
| `chromeTabsProbedProfiles` | {'int': 2775} |
| `chromeUtilityPssKb` | {'int': 2775} |
| `desktopPssKb` | {'int': 2775} |
| `hostPssKb` | {'int': 2775} |
| `initMode` | {'str': 2775} |
| `kind` | {'str': 2775} |
| `memAvailableKb` | {'int': 2775} |
| `memTotalKb` | {'int': 2775} |
| `memoryTuning` | {'bool': 2775} |
| `otherPssKb` | {'int': 2775} |
| `processes` | {'int': 2775} |
| `pssFallbackProcesses` | {'int': 2775} |
| `pssShmemKb` | {'int': 2775} |
| `shmemKb` | {'int': 2775} |
| `systemdProcesses` | {'int': 2775} |
| `systemdPssKb` | {'int': 2775} |
| `tmpfsDevShmKb` | {'int': 2775} |
| `tmpfsOtherKb` | {'int': 2775} |
| `tmpfsRunKb` | {'int': 2775} |
| `tmpfsRunUserKb` | {'int': 2775} |
| `tmpfsTailnetKb` | {'int': 2775} |
| `tmpfsTotalUsedKb` | {'int': 2775} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2775} |
| `boundedLogPssKb` | {'int': 2775} |
| `boxNodeOtherPssKb` | {'int': 2775} |
| `boxSystemPssKb` | {'int': 2775} |
| `cookiePersistPssKb` | {'int': 2775} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2775} |
| `desktopOtherPssKb` | {'int': 2775} |
| `egressTunnelPssKb` | {'int': 2775} |
| `execDaemonPrimaryPssKb` | {'int': 2775} |
| `execDaemonWindowProcesses` | {'int': 2775} |
| `execDaemonWindowPssKb` | {'int': 2775} |
| `exitWatchPssKb` | {'int': 2775} |
| `kind` | {'str': 2775} |
| `memoryTuning` | {'bool': 2775} |
| `memoryWatchPssKb` | {'int': 2775} |
| `picomPssKb` | {'int': 2775} |
| `playwrightServerPssKb` | {'int': 2775} |
| `playwrightWorkerPssKb` | {'int': 2775} |
| `sandHostPssKb` | {'int': 2775} |
| `sessionSyncPssKb` | {'int': 2775} |
| `storeFusePssKb` | {'int': 2775} |
| `supervisorPssKb` | {'int': 2775} |
| `systemdJournaldPssKb` | {'int': 2775} |
| `systemdOtherPssKb` | {'int': 2775} |
| `trustAnchorsPssKb` | {'int': 2775} |
| `uaGovernorPssKb` | {'int': 2775} |
| `unrecognizedNodeProcesses` | {'int': 2775} |
| `unrecognizedNodePssKb` | {'int': 2775} |
| `unrecognizedOtherPssKb` | {'int': 2775} |
| `webBotAuthPssKb` | {'int': 2775} |
| `websockifyPssKb` | {'int': 2775} |
| `windowRouterPssKb` | {'int': 2775} |
| `x11vncPssKb` | {'int': 2775} |
| `xfcePanelPssKb` | {'int': 2775} |
| `xfwm4PssKb` | {'int': 2775} |
| `xvfbPssKb` | {'int': 2775} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 554} |
| `kind` | {'str': 554} |
| `source` | {'str': 554} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2775 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
