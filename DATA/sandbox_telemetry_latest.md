# sandbox_telemetry_parse — 2026-12-30 18:12:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3458057 lines=4914
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2232 |
| `process_role_sample` | 2232 |
| `store_fuse_start` | 442 |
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
| `chromeBrowserPssKb` | {'int': 2232} |
| `chromeGpuPssKb` | {'int': 2232} |
| `chromeOtherPssKb` | {'int': 2232} |
| `chromeProcesses` | {'int': 2232} |
| `chromeProfiles` | {'int': 2232} |
| `chromeRendererMaxPssKb` | {'int': 2232} |
| `chromeRendererPssKb` | {'int': 2232} |
| `chromeRenderers` | {'int': 2232} |
| `chromeTabs` | {'int': 2232} |
| `chromeTabsProbedProfiles` | {'int': 2232} |
| `chromeUtilityPssKb` | {'int': 2232} |
| `desktopPssKb` | {'int': 2232} |
| `hostPssKb` | {'int': 2232} |
| `initMode` | {'str': 2232} |
| `kind` | {'str': 2232} |
| `memAvailableKb` | {'int': 2232} |
| `memTotalKb` | {'int': 2232} |
| `memoryTuning` | {'bool': 2232} |
| `otherPssKb` | {'int': 2232} |
| `processes` | {'int': 2232} |
| `pssFallbackProcesses` | {'int': 2232} |
| `pssShmemKb` | {'int': 2232} |
| `shmemKb` | {'int': 2232} |
| `systemdProcesses` | {'int': 2232} |
| `systemdPssKb` | {'int': 2232} |
| `tmpfsDevShmKb` | {'int': 2232} |
| `tmpfsOtherKb` | {'int': 2232} |
| `tmpfsRunKb` | {'int': 2232} |
| `tmpfsRunUserKb` | {'int': 2232} |
| `tmpfsTailnetKb` | {'int': 2232} |
| `tmpfsTotalUsedKb` | {'int': 2232} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2232} |
| `boundedLogPssKb` | {'int': 2232} |
| `boxNodeOtherPssKb` | {'int': 2232} |
| `boxSystemPssKb` | {'int': 2232} |
| `cookiePersistPssKb` | {'int': 2232} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2232} |
| `desktopOtherPssKb` | {'int': 2232} |
| `egressTunnelPssKb` | {'int': 2232} |
| `execDaemonPrimaryPssKb` | {'int': 2232} |
| `execDaemonWindowProcesses` | {'int': 2232} |
| `execDaemonWindowPssKb` | {'int': 2232} |
| `exitWatchPssKb` | {'int': 2232} |
| `kind` | {'str': 2232} |
| `memoryTuning` | {'bool': 2232} |
| `memoryWatchPssKb` | {'int': 2232} |
| `picomPssKb` | {'int': 2232} |
| `playwrightServerPssKb` | {'int': 2232} |
| `playwrightWorkerPssKb` | {'int': 2232} |
| `sandHostPssKb` | {'int': 2232} |
| `sessionSyncPssKb` | {'int': 2232} |
| `storeFusePssKb` | {'int': 2232} |
| `supervisorPssKb` | {'int': 2232} |
| `systemdJournaldPssKb` | {'int': 2232} |
| `systemdOtherPssKb` | {'int': 2232} |
| `trustAnchorsPssKb` | {'int': 2232} |
| `uaGovernorPssKb` | {'int': 2232} |
| `unrecognizedNodeProcesses` | {'int': 2232} |
| `unrecognizedNodePssKb` | {'int': 2232} |
| `unrecognizedOtherPssKb` | {'int': 2232} |
| `webBotAuthPssKb` | {'int': 2232} |
| `websockifyPssKb` | {'int': 2232} |
| `windowRouterPssKb` | {'int': 2232} |
| `x11vncPssKb` | {'int': 2232} |
| `xfcePanelPssKb` | {'int': 2232} |
| `xfwm4PssKb` | {'int': 2232} |
| `xvfbPssKb` | {'int': 2232} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 442} |
| `kind` | {'str': 442} |
| `source` | {'str': 442} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2232 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
