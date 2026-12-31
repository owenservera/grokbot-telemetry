# sandbox_telemetry_parse — 2026-12-31 23:28:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5344495 lines=7624
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3448 |
| `process_role_sample` | 3448 |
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
| `chromeBrowserPssKb` | {'int': 3448} |
| `chromeGpuPssKb` | {'int': 3448} |
| `chromeOtherPssKb` | {'int': 3448} |
| `chromeProcesses` | {'int': 3448} |
| `chromeProfiles` | {'int': 3448} |
| `chromeRendererMaxPssKb` | {'int': 3448} |
| `chromeRendererPssKb` | {'int': 3448} |
| `chromeRenderers` | {'int': 3448} |
| `chromeTabs` | {'int': 3448} |
| `chromeTabsProbedProfiles` | {'int': 3448} |
| `chromeUtilityPssKb` | {'int': 3448} |
| `desktopPssKb` | {'int': 3448} |
| `hostPssKb` | {'int': 3448} |
| `initMode` | {'str': 3448} |
| `kind` | {'str': 3448} |
| `memAvailableKb` | {'int': 3448} |
| `memTotalKb` | {'int': 3448} |
| `memoryTuning` | {'bool': 3448} |
| `otherPssKb` | {'int': 3448} |
| `processes` | {'int': 3448} |
| `pssFallbackProcesses` | {'int': 3448} |
| `pssShmemKb` | {'int': 3448} |
| `shmemKb` | {'int': 3448} |
| `systemdProcesses` | {'int': 3448} |
| `systemdPssKb` | {'int': 3448} |
| `tmpfsDevShmKb` | {'int': 3448} |
| `tmpfsOtherKb` | {'int': 3448} |
| `tmpfsRunKb` | {'int': 3448} |
| `tmpfsRunUserKb` | {'int': 3448} |
| `tmpfsTailnetKb` | {'int': 3448} |
| `tmpfsTotalUsedKb` | {'int': 3448} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3448} |
| `boundedLogPssKb` | {'int': 3448} |
| `boxNodeOtherPssKb` | {'int': 3448} |
| `boxSystemPssKb` | {'int': 3448} |
| `cookiePersistPssKb` | {'int': 3448} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3448} |
| `desktopOtherPssKb` | {'int': 3448} |
| `egressTunnelPssKb` | {'int': 3448} |
| `execDaemonPrimaryPssKb` | {'int': 3448} |
| `execDaemonWindowProcesses` | {'int': 3448} |
| `execDaemonWindowPssKb` | {'int': 3448} |
| `exitWatchPssKb` | {'int': 3448} |
| `kind` | {'str': 3448} |
| `memoryTuning` | {'bool': 3448} |
| `memoryWatchPssKb` | {'int': 3448} |
| `picomPssKb` | {'int': 3448} |
| `playwrightServerPssKb` | {'int': 3448} |
| `playwrightWorkerPssKb` | {'int': 3448} |
| `sandHostPssKb` | {'int': 3448} |
| `sessionSyncPssKb` | {'int': 3448} |
| `storeFusePssKb` | {'int': 3448} |
| `supervisorPssKb` | {'int': 3448} |
| `systemdJournaldPssKb` | {'int': 3448} |
| `systemdOtherPssKb` | {'int': 3448} |
| `trustAnchorsPssKb` | {'int': 3448} |
| `uaGovernorPssKb` | {'int': 3448} |
| `unrecognizedNodeProcesses` | {'int': 3448} |
| `unrecognizedNodePssKb` | {'int': 3448} |
| `unrecognizedOtherPssKb` | {'int': 3448} |
| `webBotAuthPssKb` | {'int': 3448} |
| `websockifyPssKb` | {'int': 3448} |
| `windowRouterPssKb` | {'int': 3448} |
| `x11vncPssKb` | {'int': 3448} |
| `xfcePanelPssKb` | {'int': 3448} |
| `xfwm4PssKb` | {'int': 3448} |
| `xvfbPssKb` | {'int': 3448} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 716} |
| `kind` | {'str': 716} |
| `source` | {'str': 716} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3448 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
