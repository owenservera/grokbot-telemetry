# sandbox_telemetry_parse — 2026-12-31 00:22:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3870581 lines=5504
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2498 |
| `process_role_sample` | 2498 |
| `store_fuse_start` | 496 |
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
| `chromeBrowserPssKb` | {'int': 2498} |
| `chromeGpuPssKb` | {'int': 2498} |
| `chromeOtherPssKb` | {'int': 2498} |
| `chromeProcesses` | {'int': 2498} |
| `chromeProfiles` | {'int': 2498} |
| `chromeRendererMaxPssKb` | {'int': 2498} |
| `chromeRendererPssKb` | {'int': 2498} |
| `chromeRenderers` | {'int': 2498} |
| `chromeTabs` | {'int': 2498} |
| `chromeTabsProbedProfiles` | {'int': 2498} |
| `chromeUtilityPssKb` | {'int': 2498} |
| `desktopPssKb` | {'int': 2498} |
| `hostPssKb` | {'int': 2498} |
| `initMode` | {'str': 2498} |
| `kind` | {'str': 2498} |
| `memAvailableKb` | {'int': 2498} |
| `memTotalKb` | {'int': 2498} |
| `memoryTuning` | {'bool': 2498} |
| `otherPssKb` | {'int': 2498} |
| `processes` | {'int': 2498} |
| `pssFallbackProcesses` | {'int': 2498} |
| `pssShmemKb` | {'int': 2498} |
| `shmemKb` | {'int': 2498} |
| `systemdProcesses` | {'int': 2498} |
| `systemdPssKb` | {'int': 2498} |
| `tmpfsDevShmKb` | {'int': 2498} |
| `tmpfsOtherKb` | {'int': 2498} |
| `tmpfsRunKb` | {'int': 2498} |
| `tmpfsRunUserKb` | {'int': 2498} |
| `tmpfsTailnetKb` | {'int': 2498} |
| `tmpfsTotalUsedKb` | {'int': 2498} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2498} |
| `boundedLogPssKb` | {'int': 2498} |
| `boxNodeOtherPssKb` | {'int': 2498} |
| `boxSystemPssKb` | {'int': 2498} |
| `cookiePersistPssKb` | {'int': 2498} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2498} |
| `desktopOtherPssKb` | {'int': 2498} |
| `egressTunnelPssKb` | {'int': 2498} |
| `execDaemonPrimaryPssKb` | {'int': 2498} |
| `execDaemonWindowProcesses` | {'int': 2498} |
| `execDaemonWindowPssKb` | {'int': 2498} |
| `exitWatchPssKb` | {'int': 2498} |
| `kind` | {'str': 2498} |
| `memoryTuning` | {'bool': 2498} |
| `memoryWatchPssKb` | {'int': 2498} |
| `picomPssKb` | {'int': 2498} |
| `playwrightServerPssKb` | {'int': 2498} |
| `playwrightWorkerPssKb` | {'int': 2498} |
| `sandHostPssKb` | {'int': 2498} |
| `sessionSyncPssKb` | {'int': 2498} |
| `storeFusePssKb` | {'int': 2498} |
| `supervisorPssKb` | {'int': 2498} |
| `systemdJournaldPssKb` | {'int': 2498} |
| `systemdOtherPssKb` | {'int': 2498} |
| `trustAnchorsPssKb` | {'int': 2498} |
| `uaGovernorPssKb` | {'int': 2498} |
| `unrecognizedNodeProcesses` | {'int': 2498} |
| `unrecognizedNodePssKb` | {'int': 2498} |
| `unrecognizedOtherPssKb` | {'int': 2498} |
| `webBotAuthPssKb` | {'int': 2498} |
| `websockifyPssKb` | {'int': 2498} |
| `windowRouterPssKb` | {'int': 2498} |
| `x11vncPssKb` | {'int': 2498} |
| `xfcePanelPssKb` | {'int': 2498} |
| `xfwm4PssKb` | {'int': 2498} |
| `xvfbPssKb` | {'int': 2498} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 496} |
| `kind` | {'str': 496} |
| `source` | {'str': 496} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2498 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
