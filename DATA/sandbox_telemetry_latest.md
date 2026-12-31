# sandbox_telemetry_parse — 2026-12-31 18:00:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5004496 lines=7132
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3229 |
| `process_role_sample` | 3229 |
| `store_fuse_start` | 662 |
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
| `chromeBrowserPssKb` | {'int': 3229} |
| `chromeGpuPssKb` | {'int': 3229} |
| `chromeOtherPssKb` | {'int': 3229} |
| `chromeProcesses` | {'int': 3229} |
| `chromeProfiles` | {'int': 3229} |
| `chromeRendererMaxPssKb` | {'int': 3229} |
| `chromeRendererPssKb` | {'int': 3229} |
| `chromeRenderers` | {'int': 3229} |
| `chromeTabs` | {'int': 3229} |
| `chromeTabsProbedProfiles` | {'int': 3229} |
| `chromeUtilityPssKb` | {'int': 3229} |
| `desktopPssKb` | {'int': 3229} |
| `hostPssKb` | {'int': 3229} |
| `initMode` | {'str': 3229} |
| `kind` | {'str': 3229} |
| `memAvailableKb` | {'int': 3229} |
| `memTotalKb` | {'int': 3229} |
| `memoryTuning` | {'bool': 3229} |
| `otherPssKb` | {'int': 3229} |
| `processes` | {'int': 3229} |
| `pssFallbackProcesses` | {'int': 3229} |
| `pssShmemKb` | {'int': 3229} |
| `shmemKb` | {'int': 3229} |
| `systemdProcesses` | {'int': 3229} |
| `systemdPssKb` | {'int': 3229} |
| `tmpfsDevShmKb` | {'int': 3229} |
| `tmpfsOtherKb` | {'int': 3229} |
| `tmpfsRunKb` | {'int': 3229} |
| `tmpfsRunUserKb` | {'int': 3229} |
| `tmpfsTailnetKb` | {'int': 3229} |
| `tmpfsTotalUsedKb` | {'int': 3229} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3229} |
| `boundedLogPssKb` | {'int': 3229} |
| `boxNodeOtherPssKb` | {'int': 3229} |
| `boxSystemPssKb` | {'int': 3229} |
| `cookiePersistPssKb` | {'int': 3229} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3229} |
| `desktopOtherPssKb` | {'int': 3229} |
| `egressTunnelPssKb` | {'int': 3229} |
| `execDaemonPrimaryPssKb` | {'int': 3229} |
| `execDaemonWindowProcesses` | {'int': 3229} |
| `execDaemonWindowPssKb` | {'int': 3229} |
| `exitWatchPssKb` | {'int': 3229} |
| `kind` | {'str': 3229} |
| `memoryTuning` | {'bool': 3229} |
| `memoryWatchPssKb` | {'int': 3229} |
| `picomPssKb` | {'int': 3229} |
| `playwrightServerPssKb` | {'int': 3229} |
| `playwrightWorkerPssKb` | {'int': 3229} |
| `sandHostPssKb` | {'int': 3229} |
| `sessionSyncPssKb` | {'int': 3229} |
| `storeFusePssKb` | {'int': 3229} |
| `supervisorPssKb` | {'int': 3229} |
| `systemdJournaldPssKb` | {'int': 3229} |
| `systemdOtherPssKb` | {'int': 3229} |
| `trustAnchorsPssKb` | {'int': 3229} |
| `uaGovernorPssKb` | {'int': 3229} |
| `unrecognizedNodeProcesses` | {'int': 3229} |
| `unrecognizedNodePssKb` | {'int': 3229} |
| `unrecognizedOtherPssKb` | {'int': 3229} |
| `webBotAuthPssKb` | {'int': 3229} |
| `websockifyPssKb` | {'int': 3229} |
| `windowRouterPssKb` | {'int': 3229} |
| `x11vncPssKb` | {'int': 3229} |
| `xfcePanelPssKb` | {'int': 3229} |
| `xfwm4PssKb` | {'int': 3229} |
| `xvfbPssKb` | {'int': 3229} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 662} |
| `kind` | {'str': 662} |
| `source` | {'str': 662} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3229 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
