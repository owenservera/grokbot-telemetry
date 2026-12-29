# sandbox_telemetry_parse — 2026-12-29 09:39:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1306483 lines=1859
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 843 |
| `process_role_sample` | 843 |
| `store_fuse_start` | 165 |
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
| `chromeBrowserPssKb` | {'int': 843} |
| `chromeGpuPssKb` | {'int': 843} |
| `chromeOtherPssKb` | {'int': 843} |
| `chromeProcesses` | {'int': 843} |
| `chromeProfiles` | {'int': 843} |
| `chromeRendererMaxPssKb` | {'int': 843} |
| `chromeRendererPssKb` | {'int': 843} |
| `chromeRenderers` | {'int': 843} |
| `chromeTabs` | {'int': 843} |
| `chromeTabsProbedProfiles` | {'int': 843} |
| `chromeUtilityPssKb` | {'int': 843} |
| `desktopPssKb` | {'int': 843} |
| `hostPssKb` | {'int': 843} |
| `initMode` | {'str': 843} |
| `kind` | {'str': 843} |
| `memAvailableKb` | {'int': 843} |
| `memTotalKb` | {'int': 843} |
| `memoryTuning` | {'bool': 843} |
| `otherPssKb` | {'int': 843} |
| `processes` | {'int': 843} |
| `pssFallbackProcesses` | {'int': 843} |
| `pssShmemKb` | {'int': 843} |
| `shmemKb` | {'int': 843} |
| `systemdProcesses` | {'int': 843} |
| `systemdPssKb` | {'int': 843} |
| `tmpfsDevShmKb` | {'int': 843} |
| `tmpfsOtherKb` | {'int': 843} |
| `tmpfsRunKb` | {'int': 843} |
| `tmpfsRunUserKb` | {'int': 843} |
| `tmpfsTailnetKb` | {'int': 843} |
| `tmpfsTotalUsedKb` | {'int': 843} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 843} |
| `boundedLogPssKb` | {'int': 843} |
| `boxNodeOtherPssKb` | {'int': 843} |
| `boxSystemPssKb` | {'int': 843} |
| `cookiePersistPssKb` | {'int': 843} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 843} |
| `desktopOtherPssKb` | {'int': 843} |
| `egressTunnelPssKb` | {'int': 843} |
| `execDaemonPrimaryPssKb` | {'int': 843} |
| `execDaemonWindowProcesses` | {'int': 843} |
| `execDaemonWindowPssKb` | {'int': 843} |
| `exitWatchPssKb` | {'int': 843} |
| `kind` | {'str': 843} |
| `memoryTuning` | {'bool': 843} |
| `memoryWatchPssKb` | {'int': 843} |
| `picomPssKb` | {'int': 843} |
| `playwrightServerPssKb` | {'int': 843} |
| `playwrightWorkerPssKb` | {'int': 843} |
| `sandHostPssKb` | {'int': 843} |
| `sessionSyncPssKb` | {'int': 843} |
| `storeFusePssKb` | {'int': 843} |
| `supervisorPssKb` | {'int': 843} |
| `systemdJournaldPssKb` | {'int': 843} |
| `systemdOtherPssKb` | {'int': 843} |
| `trustAnchorsPssKb` | {'int': 843} |
| `uaGovernorPssKb` | {'int': 843} |
| `unrecognizedNodeProcesses` | {'int': 843} |
| `unrecognizedNodePssKb` | {'int': 843} |
| `unrecognizedOtherPssKb` | {'int': 843} |
| `webBotAuthPssKb` | {'int': 843} |
| `websockifyPssKb` | {'int': 843} |
| `windowRouterPssKb` | {'int': 843} |
| `x11vncPssKb` | {'int': 843} |
| `xfcePanelPssKb` | {'int': 843} |
| `xfwm4PssKb` | {'int': 843} |
| `xvfbPssKb` | {'int': 843} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 165} |
| `kind` | {'str': 165} |
| `source` | {'str': 165} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=843 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
