# sandbox_telemetry_parse — 2026-12-31 18:44:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5041989 lines=7189
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3253 |
| `process_role_sample` | 3253 |
| `store_fuse_start` | 671 |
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
| `chromeBrowserPssKb` | {'int': 3253} |
| `chromeGpuPssKb` | {'int': 3253} |
| `chromeOtherPssKb` | {'int': 3253} |
| `chromeProcesses` | {'int': 3253} |
| `chromeProfiles` | {'int': 3253} |
| `chromeRendererMaxPssKb` | {'int': 3253} |
| `chromeRendererPssKb` | {'int': 3253} |
| `chromeRenderers` | {'int': 3253} |
| `chromeTabs` | {'int': 3253} |
| `chromeTabsProbedProfiles` | {'int': 3253} |
| `chromeUtilityPssKb` | {'int': 3253} |
| `desktopPssKb` | {'int': 3253} |
| `hostPssKb` | {'int': 3253} |
| `initMode` | {'str': 3253} |
| `kind` | {'str': 3253} |
| `memAvailableKb` | {'int': 3253} |
| `memTotalKb` | {'int': 3253} |
| `memoryTuning` | {'bool': 3253} |
| `otherPssKb` | {'int': 3253} |
| `processes` | {'int': 3253} |
| `pssFallbackProcesses` | {'int': 3253} |
| `pssShmemKb` | {'int': 3253} |
| `shmemKb` | {'int': 3253} |
| `systemdProcesses` | {'int': 3253} |
| `systemdPssKb` | {'int': 3253} |
| `tmpfsDevShmKb` | {'int': 3253} |
| `tmpfsOtherKb` | {'int': 3253} |
| `tmpfsRunKb` | {'int': 3253} |
| `tmpfsRunUserKb` | {'int': 3253} |
| `tmpfsTailnetKb` | {'int': 3253} |
| `tmpfsTotalUsedKb` | {'int': 3253} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3253} |
| `boundedLogPssKb` | {'int': 3253} |
| `boxNodeOtherPssKb` | {'int': 3253} |
| `boxSystemPssKb` | {'int': 3253} |
| `cookiePersistPssKb` | {'int': 3253} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3253} |
| `desktopOtherPssKb` | {'int': 3253} |
| `egressTunnelPssKb` | {'int': 3253} |
| `execDaemonPrimaryPssKb` | {'int': 3253} |
| `execDaemonWindowProcesses` | {'int': 3253} |
| `execDaemonWindowPssKb` | {'int': 3253} |
| `exitWatchPssKb` | {'int': 3253} |
| `kind` | {'str': 3253} |
| `memoryTuning` | {'bool': 3253} |
| `memoryWatchPssKb` | {'int': 3253} |
| `picomPssKb` | {'int': 3253} |
| `playwrightServerPssKb` | {'int': 3253} |
| `playwrightWorkerPssKb` | {'int': 3253} |
| `sandHostPssKb` | {'int': 3253} |
| `sessionSyncPssKb` | {'int': 3253} |
| `storeFusePssKb` | {'int': 3253} |
| `supervisorPssKb` | {'int': 3253} |
| `systemdJournaldPssKb` | {'int': 3253} |
| `systemdOtherPssKb` | {'int': 3253} |
| `trustAnchorsPssKb` | {'int': 3253} |
| `uaGovernorPssKb` | {'int': 3253} |
| `unrecognizedNodeProcesses` | {'int': 3253} |
| `unrecognizedNodePssKb` | {'int': 3253} |
| `unrecognizedOtherPssKb` | {'int': 3253} |
| `webBotAuthPssKb` | {'int': 3253} |
| `websockifyPssKb` | {'int': 3253} |
| `windowRouterPssKb` | {'int': 3253} |
| `x11vncPssKb` | {'int': 3253} |
| `xfcePanelPssKb` | {'int': 3253} |
| `xfwm4PssKb` | {'int': 3253} |
| `xvfbPssKb` | {'int': 3253} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 671} |
| `kind` | {'str': 671} |
| `source` | {'str': 671} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3253 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
