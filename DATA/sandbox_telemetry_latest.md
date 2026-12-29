# sandbox_telemetry_parse — 2026-12-29 18:06:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1862548 lines=2651
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1202 |
| `process_role_sample` | 1202 |
| `store_fuse_start` | 239 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1202} |
| `chromeGpuPssKb` | {'int': 1202} |
| `chromeOtherPssKb` | {'int': 1202} |
| `chromeProcesses` | {'int': 1202} |
| `chromeProfiles` | {'int': 1202} |
| `chromeRendererMaxPssKb` | {'int': 1202} |
| `chromeRendererPssKb` | {'int': 1202} |
| `chromeRenderers` | {'int': 1202} |
| `chromeTabs` | {'int': 1202} |
| `chromeTabsProbedProfiles` | {'int': 1202} |
| `chromeUtilityPssKb` | {'int': 1202} |
| `desktopPssKb` | {'int': 1202} |
| `hostPssKb` | {'int': 1202} |
| `initMode` | {'str': 1202} |
| `kind` | {'str': 1202} |
| `memAvailableKb` | {'int': 1202} |
| `memTotalKb` | {'int': 1202} |
| `memoryTuning` | {'bool': 1202} |
| `otherPssKb` | {'int': 1202} |
| `processes` | {'int': 1202} |
| `pssFallbackProcesses` | {'int': 1202} |
| `pssShmemKb` | {'int': 1202} |
| `shmemKb` | {'int': 1202} |
| `systemdProcesses` | {'int': 1202} |
| `systemdPssKb` | {'int': 1202} |
| `tmpfsDevShmKb` | {'int': 1202} |
| `tmpfsOtherKb` | {'int': 1202} |
| `tmpfsRunKb` | {'int': 1202} |
| `tmpfsRunUserKb` | {'int': 1202} |
| `tmpfsTailnetKb` | {'int': 1202} |
| `tmpfsTotalUsedKb` | {'int': 1202} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1202} |
| `boundedLogPssKb` | {'int': 1202} |
| `boxNodeOtherPssKb` | {'int': 1202} |
| `boxSystemPssKb` | {'int': 1202} |
| `cookiePersistPssKb` | {'int': 1202} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1202} |
| `desktopOtherPssKb` | {'int': 1202} |
| `egressTunnelPssKb` | {'int': 1202} |
| `execDaemonPrimaryPssKb` | {'int': 1202} |
| `execDaemonWindowProcesses` | {'int': 1202} |
| `execDaemonWindowPssKb` | {'int': 1202} |
| `exitWatchPssKb` | {'int': 1202} |
| `kind` | {'str': 1202} |
| `memoryTuning` | {'bool': 1202} |
| `memoryWatchPssKb` | {'int': 1202} |
| `picomPssKb` | {'int': 1202} |
| `playwrightServerPssKb` | {'int': 1202} |
| `playwrightWorkerPssKb` | {'int': 1202} |
| `sandHostPssKb` | {'int': 1202} |
| `sessionSyncPssKb` | {'int': 1202} |
| `storeFusePssKb` | {'int': 1202} |
| `supervisorPssKb` | {'int': 1202} |
| `systemdJournaldPssKb` | {'int': 1202} |
| `systemdOtherPssKb` | {'int': 1202} |
| `trustAnchorsPssKb` | {'int': 1202} |
| `uaGovernorPssKb` | {'int': 1202} |
| `unrecognizedNodeProcesses` | {'int': 1202} |
| `unrecognizedNodePssKb` | {'int': 1202} |
| `unrecognizedOtherPssKb` | {'int': 1202} |
| `webBotAuthPssKb` | {'int': 1202} |
| `websockifyPssKb` | {'int': 1202} |
| `windowRouterPssKb` | {'int': 1202} |
| `x11vncPssKb` | {'int': 1202} |
| `xfcePanelPssKb` | {'int': 1202} |
| `xfwm4PssKb` | {'int': 1202} |
| `xvfbPssKb` | {'int': 1202} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 239} |
| `kind` | {'str': 239} |
| `source` | {'str': 239} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1202 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
