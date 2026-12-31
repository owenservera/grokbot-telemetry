# sandbox_telemetry_parse — 2026-12-31 23:29:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5346030 lines=7626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3449 |
| `process_role_sample` | 3449 |
| `store_fuse_start` | 716 |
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
| `chromeBrowserPssKb` | {'int': 3449} |
| `chromeGpuPssKb` | {'int': 3449} |
| `chromeOtherPssKb` | {'int': 3449} |
| `chromeProcesses` | {'int': 3449} |
| `chromeProfiles` | {'int': 3449} |
| `chromeRendererMaxPssKb` | {'int': 3449} |
| `chromeRendererPssKb` | {'int': 3449} |
| `chromeRenderers` | {'int': 3449} |
| `chromeTabs` | {'int': 3449} |
| `chromeTabsProbedProfiles` | {'int': 3449} |
| `chromeUtilityPssKb` | {'int': 3449} |
| `desktopPssKb` | {'int': 3449} |
| `hostPssKb` | {'int': 3449} |
| `initMode` | {'str': 3449} |
| `kind` | {'str': 3449} |
| `memAvailableKb` | {'int': 3449} |
| `memTotalKb` | {'int': 3449} |
| `memoryTuning` | {'bool': 3449} |
| `otherPssKb` | {'int': 3449} |
| `processes` | {'int': 3449} |
| `pssFallbackProcesses` | {'int': 3449} |
| `pssShmemKb` | {'int': 3449} |
| `shmemKb` | {'int': 3449} |
| `systemdProcesses` | {'int': 3449} |
| `systemdPssKb` | {'int': 3449} |
| `tmpfsDevShmKb` | {'int': 3449} |
| `tmpfsOtherKb` | {'int': 3449} |
| `tmpfsRunKb` | {'int': 3449} |
| `tmpfsRunUserKb` | {'int': 3449} |
| `tmpfsTailnetKb` | {'int': 3449} |
| `tmpfsTotalUsedKb` | {'int': 3449} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3449} |
| `boundedLogPssKb` | {'int': 3449} |
| `boxNodeOtherPssKb` | {'int': 3449} |
| `boxSystemPssKb` | {'int': 3449} |
| `cookiePersistPssKb` | {'int': 3449} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3449} |
| `desktopOtherPssKb` | {'int': 3449} |
| `egressTunnelPssKb` | {'int': 3449} |
| `execDaemonPrimaryPssKb` | {'int': 3449} |
| `execDaemonWindowProcesses` | {'int': 3449} |
| `execDaemonWindowPssKb` | {'int': 3449} |
| `exitWatchPssKb` | {'int': 3449} |
| `kind` | {'str': 3449} |
| `memoryTuning` | {'bool': 3449} |
| `memoryWatchPssKb` | {'int': 3449} |
| `picomPssKb` | {'int': 3449} |
| `playwrightServerPssKb` | {'int': 3449} |
| `playwrightWorkerPssKb` | {'int': 3449} |
| `sandHostPssKb` | {'int': 3449} |
| `sessionSyncPssKb` | {'int': 3449} |
| `storeFusePssKb` | {'int': 3449} |
| `supervisorPssKb` | {'int': 3449} |
| `systemdJournaldPssKb` | {'int': 3449} |
| `systemdOtherPssKb` | {'int': 3449} |
| `trustAnchorsPssKb` | {'int': 3449} |
| `uaGovernorPssKb` | {'int': 3449} |
| `unrecognizedNodeProcesses` | {'int': 3449} |
| `unrecognizedNodePssKb` | {'int': 3449} |
| `unrecognizedOtherPssKb` | {'int': 3449} |
| `webBotAuthPssKb` | {'int': 3449} |
| `websockifyPssKb` | {'int': 3449} |
| `windowRouterPssKb` | {'int': 3449} |
| `x11vncPssKb` | {'int': 3449} |
| `xfcePanelPssKb` | {'int': 3449} |
| `xfwm4PssKb` | {'int': 3449} |
| `xvfbPssKb` | {'int': 3449} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 716} |
| `kind` | {'str': 716} |
| `source` | {'str': 716} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3449 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
