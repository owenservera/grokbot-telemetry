# sandbox_telemetry_parse — 2026-12-30 21:41:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3692169 lines=5248
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2383 |
| `process_role_sample` | 2383 |
| `store_fuse_start` | 472 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2383} |
| `chromeGpuPssKb` | {'int': 2383} |
| `chromeOtherPssKb` | {'int': 2383} |
| `chromeProcesses` | {'int': 2383} |
| `chromeProfiles` | {'int': 2383} |
| `chromeRendererMaxPssKb` | {'int': 2383} |
| `chromeRendererPssKb` | {'int': 2383} |
| `chromeRenderers` | {'int': 2383} |
| `chromeTabs` | {'int': 2383} |
| `chromeTabsProbedProfiles` | {'int': 2383} |
| `chromeUtilityPssKb` | {'int': 2383} |
| `desktopPssKb` | {'int': 2383} |
| `hostPssKb` | {'int': 2383} |
| `initMode` | {'str': 2383} |
| `kind` | {'str': 2383} |
| `memAvailableKb` | {'int': 2383} |
| `memTotalKb` | {'int': 2383} |
| `memoryTuning` | {'bool': 2383} |
| `otherPssKb` | {'int': 2383} |
| `processes` | {'int': 2383} |
| `pssFallbackProcesses` | {'int': 2383} |
| `pssShmemKb` | {'int': 2383} |
| `shmemKb` | {'int': 2383} |
| `systemdProcesses` | {'int': 2383} |
| `systemdPssKb` | {'int': 2383} |
| `tmpfsDevShmKb` | {'int': 2383} |
| `tmpfsOtherKb` | {'int': 2383} |
| `tmpfsRunKb` | {'int': 2383} |
| `tmpfsRunUserKb` | {'int': 2383} |
| `tmpfsTailnetKb` | {'int': 2383} |
| `tmpfsTotalUsedKb` | {'int': 2383} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2383} |
| `boundedLogPssKb` | {'int': 2383} |
| `boxNodeOtherPssKb` | {'int': 2383} |
| `boxSystemPssKb` | {'int': 2383} |
| `cookiePersistPssKb` | {'int': 2383} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2383} |
| `desktopOtherPssKb` | {'int': 2383} |
| `egressTunnelPssKb` | {'int': 2383} |
| `execDaemonPrimaryPssKb` | {'int': 2383} |
| `execDaemonWindowProcesses` | {'int': 2383} |
| `execDaemonWindowPssKb` | {'int': 2383} |
| `exitWatchPssKb` | {'int': 2383} |
| `kind` | {'str': 2383} |
| `memoryTuning` | {'bool': 2383} |
| `memoryWatchPssKb` | {'int': 2383} |
| `picomPssKb` | {'int': 2383} |
| `playwrightServerPssKb` | {'int': 2383} |
| `playwrightWorkerPssKb` | {'int': 2383} |
| `sandHostPssKb` | {'int': 2383} |
| `sessionSyncPssKb` | {'int': 2383} |
| `storeFusePssKb` | {'int': 2383} |
| `supervisorPssKb` | {'int': 2383} |
| `systemdJournaldPssKb` | {'int': 2383} |
| `systemdOtherPssKb` | {'int': 2383} |
| `trustAnchorsPssKb` | {'int': 2383} |
| `uaGovernorPssKb` | {'int': 2383} |
| `unrecognizedNodeProcesses` | {'int': 2383} |
| `unrecognizedNodePssKb` | {'int': 2383} |
| `unrecognizedOtherPssKb` | {'int': 2383} |
| `webBotAuthPssKb` | {'int': 2383} |
| `websockifyPssKb` | {'int': 2383} |
| `windowRouterPssKb` | {'int': 2383} |
| `x11vncPssKb` | {'int': 2383} |
| `xfcePanelPssKb` | {'int': 2383} |
| `xfwm4PssKb` | {'int': 2383} |
| `xvfbPssKb` | {'int': 2383} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 472} |
| `kind` | {'str': 472} |
| `source` | {'str': 472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2383 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
