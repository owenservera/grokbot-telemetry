# sandbox_telemetry_parse — 2026-12-31 01:17:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3927869 lines=5585
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2535 |
| `process_role_sample` | 2535 |
| `store_fuse_start` | 503 |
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
| `chromeBrowserPssKb` | {'int': 2535} |
| `chromeGpuPssKb` | {'int': 2535} |
| `chromeOtherPssKb` | {'int': 2535} |
| `chromeProcesses` | {'int': 2535} |
| `chromeProfiles` | {'int': 2535} |
| `chromeRendererMaxPssKb` | {'int': 2535} |
| `chromeRendererPssKb` | {'int': 2535} |
| `chromeRenderers` | {'int': 2535} |
| `chromeTabs` | {'int': 2535} |
| `chromeTabsProbedProfiles` | {'int': 2535} |
| `chromeUtilityPssKb` | {'int': 2535} |
| `desktopPssKb` | {'int': 2535} |
| `hostPssKb` | {'int': 2535} |
| `initMode` | {'str': 2535} |
| `kind` | {'str': 2535} |
| `memAvailableKb` | {'int': 2535} |
| `memTotalKb` | {'int': 2535} |
| `memoryTuning` | {'bool': 2535} |
| `otherPssKb` | {'int': 2535} |
| `processes` | {'int': 2535} |
| `pssFallbackProcesses` | {'int': 2535} |
| `pssShmemKb` | {'int': 2535} |
| `shmemKb` | {'int': 2535} |
| `systemdProcesses` | {'int': 2535} |
| `systemdPssKb` | {'int': 2535} |
| `tmpfsDevShmKb` | {'int': 2535} |
| `tmpfsOtherKb` | {'int': 2535} |
| `tmpfsRunKb` | {'int': 2535} |
| `tmpfsRunUserKb` | {'int': 2535} |
| `tmpfsTailnetKb` | {'int': 2535} |
| `tmpfsTotalUsedKb` | {'int': 2535} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2535} |
| `boundedLogPssKb` | {'int': 2535} |
| `boxNodeOtherPssKb` | {'int': 2535} |
| `boxSystemPssKb` | {'int': 2535} |
| `cookiePersistPssKb` | {'int': 2535} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2535} |
| `desktopOtherPssKb` | {'int': 2535} |
| `egressTunnelPssKb` | {'int': 2535} |
| `execDaemonPrimaryPssKb` | {'int': 2535} |
| `execDaemonWindowProcesses` | {'int': 2535} |
| `execDaemonWindowPssKb` | {'int': 2535} |
| `exitWatchPssKb` | {'int': 2535} |
| `kind` | {'str': 2535} |
| `memoryTuning` | {'bool': 2535} |
| `memoryWatchPssKb` | {'int': 2535} |
| `picomPssKb` | {'int': 2535} |
| `playwrightServerPssKb` | {'int': 2535} |
| `playwrightWorkerPssKb` | {'int': 2535} |
| `sandHostPssKb` | {'int': 2535} |
| `sessionSyncPssKb` | {'int': 2535} |
| `storeFusePssKb` | {'int': 2535} |
| `supervisorPssKb` | {'int': 2535} |
| `systemdJournaldPssKb` | {'int': 2535} |
| `systemdOtherPssKb` | {'int': 2535} |
| `trustAnchorsPssKb` | {'int': 2535} |
| `uaGovernorPssKb` | {'int': 2535} |
| `unrecognizedNodeProcesses` | {'int': 2535} |
| `unrecognizedNodePssKb` | {'int': 2535} |
| `unrecognizedOtherPssKb` | {'int': 2535} |
| `webBotAuthPssKb` | {'int': 2535} |
| `websockifyPssKb` | {'int': 2535} |
| `windowRouterPssKb` | {'int': 2535} |
| `x11vncPssKb` | {'int': 2535} |
| `xfcePanelPssKb` | {'int': 2535} |
| `xfwm4PssKb` | {'int': 2535} |
| `xvfbPssKb` | {'int': 2535} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 503} |
| `kind` | {'str': 503} |
| `source` | {'str': 503} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2535 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
