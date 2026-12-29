# sandbox_telemetry_parse — 2026-12-29 03:48:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=912162 lines=1307
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 588 |
| `process_role_sample` | 588 |
| `store_fuse_start` | 123 |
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
| `chromeBrowserPssKb` | {'int': 588} |
| `chromeGpuPssKb` | {'int': 588} |
| `chromeOtherPssKb` | {'int': 588} |
| `chromeProcesses` | {'int': 588} |
| `chromeProfiles` | {'int': 588} |
| `chromeRendererMaxPssKb` | {'int': 588} |
| `chromeRendererPssKb` | {'int': 588} |
| `chromeRenderers` | {'int': 588} |
| `chromeTabs` | {'int': 588} |
| `chromeTabsProbedProfiles` | {'int': 588} |
| `chromeUtilityPssKb` | {'int': 588} |
| `desktopPssKb` | {'int': 588} |
| `hostPssKb` | {'int': 588} |
| `initMode` | {'str': 588} |
| `kind` | {'str': 588} |
| `memAvailableKb` | {'int': 588} |
| `memTotalKb` | {'int': 588} |
| `memoryTuning` | {'bool': 588} |
| `otherPssKb` | {'int': 588} |
| `processes` | {'int': 588} |
| `pssFallbackProcesses` | {'int': 588} |
| `pssShmemKb` | {'int': 588} |
| `shmemKb` | {'int': 588} |
| `systemdProcesses` | {'int': 588} |
| `systemdPssKb` | {'int': 588} |
| `tmpfsDevShmKb` | {'int': 588} |
| `tmpfsOtherKb` | {'int': 588} |
| `tmpfsRunKb` | {'int': 588} |
| `tmpfsRunUserKb` | {'int': 588} |
| `tmpfsTailnetKb` | {'int': 588} |
| `tmpfsTotalUsedKb` | {'int': 588} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 588} |
| `boundedLogPssKb` | {'int': 588} |
| `boxNodeOtherPssKb` | {'int': 588} |
| `boxSystemPssKb` | {'int': 588} |
| `cookiePersistPssKb` | {'int': 588} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 588} |
| `desktopOtherPssKb` | {'int': 588} |
| `egressTunnelPssKb` | {'int': 588} |
| `execDaemonPrimaryPssKb` | {'int': 588} |
| `execDaemonWindowProcesses` | {'int': 588} |
| `execDaemonWindowPssKb` | {'int': 588} |
| `exitWatchPssKb` | {'int': 588} |
| `kind` | {'str': 588} |
| `memoryTuning` | {'bool': 588} |
| `memoryWatchPssKb` | {'int': 588} |
| `picomPssKb` | {'int': 588} |
| `playwrightServerPssKb` | {'int': 588} |
| `playwrightWorkerPssKb` | {'int': 588} |
| `sandHostPssKb` | {'int': 588} |
| `sessionSyncPssKb` | {'int': 588} |
| `storeFusePssKb` | {'int': 588} |
| `supervisorPssKb` | {'int': 588} |
| `systemdJournaldPssKb` | {'int': 588} |
| `systemdOtherPssKb` | {'int': 588} |
| `trustAnchorsPssKb` | {'int': 588} |
| `uaGovernorPssKb` | {'int': 588} |
| `unrecognizedNodeProcesses` | {'int': 588} |
| `unrecognizedNodePssKb` | {'int': 588} |
| `unrecognizedOtherPssKb` | {'int': 588} |
| `webBotAuthPssKb` | {'int': 588} |
| `websockifyPssKb` | {'int': 588} |
| `windowRouterPssKb` | {'int': 588} |
| `x11vncPssKb` | {'int': 588} |
| `xfcePanelPssKb` | {'int': 588} |
| `xfwm4PssKb` | {'int': 588} |
| `xvfbPssKb` | {'int': 588} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 123} |
| `kind` | {'str': 123} |
| `source` | {'str': 123} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=588 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
