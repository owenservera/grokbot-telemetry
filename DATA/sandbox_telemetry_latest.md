# sandbox_telemetry_parse — 2026-12-29 00:10:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=671760 lines=965
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 433 |
| `process_role_sample` | 433 |
| `store_fuse_start` | 91 |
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
| `chromeBrowserPssKb` | {'int': 433} |
| `chromeGpuPssKb` | {'int': 433} |
| `chromeOtherPssKb` | {'int': 433} |
| `chromeProcesses` | {'int': 433} |
| `chromeProfiles` | {'int': 433} |
| `chromeRendererMaxPssKb` | {'int': 433} |
| `chromeRendererPssKb` | {'int': 433} |
| `chromeRenderers` | {'int': 433} |
| `chromeTabs` | {'int': 433} |
| `chromeTabsProbedProfiles` | {'int': 433} |
| `chromeUtilityPssKb` | {'int': 433} |
| `desktopPssKb` | {'int': 433} |
| `hostPssKb` | {'int': 433} |
| `initMode` | {'str': 433} |
| `kind` | {'str': 433} |
| `memAvailableKb` | {'int': 433} |
| `memTotalKb` | {'int': 433} |
| `memoryTuning` | {'bool': 433} |
| `otherPssKb` | {'int': 433} |
| `processes` | {'int': 433} |
| `pssFallbackProcesses` | {'int': 433} |
| `pssShmemKb` | {'int': 433} |
| `shmemKb` | {'int': 433} |
| `systemdProcesses` | {'int': 433} |
| `systemdPssKb` | {'int': 433} |
| `tmpfsDevShmKb` | {'int': 433} |
| `tmpfsOtherKb` | {'int': 433} |
| `tmpfsRunKb` | {'int': 433} |
| `tmpfsRunUserKb` | {'int': 433} |
| `tmpfsTailnetKb` | {'int': 433} |
| `tmpfsTotalUsedKb` | {'int': 433} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 433} |
| `boundedLogPssKb` | {'int': 433} |
| `boxNodeOtherPssKb` | {'int': 433} |
| `boxSystemPssKb` | {'int': 433} |
| `cookiePersistPssKb` | {'int': 433} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 433} |
| `desktopOtherPssKb` | {'int': 433} |
| `egressTunnelPssKb` | {'int': 433} |
| `execDaemonPrimaryPssKb` | {'int': 433} |
| `execDaemonWindowProcesses` | {'int': 433} |
| `execDaemonWindowPssKb` | {'int': 433} |
| `exitWatchPssKb` | {'int': 433} |
| `kind` | {'str': 433} |
| `memoryTuning` | {'bool': 433} |
| `memoryWatchPssKb` | {'int': 433} |
| `picomPssKb` | {'int': 433} |
| `playwrightServerPssKb` | {'int': 433} |
| `playwrightWorkerPssKb` | {'int': 433} |
| `sandHostPssKb` | {'int': 433} |
| `sessionSyncPssKb` | {'int': 433} |
| `storeFusePssKb` | {'int': 433} |
| `supervisorPssKb` | {'int': 433} |
| `systemdJournaldPssKb` | {'int': 433} |
| `systemdOtherPssKb` | {'int': 433} |
| `trustAnchorsPssKb` | {'int': 433} |
| `uaGovernorPssKb` | {'int': 433} |
| `unrecognizedNodeProcesses` | {'int': 433} |
| `unrecognizedNodePssKb` | {'int': 433} |
| `unrecognizedOtherPssKb` | {'int': 433} |
| `webBotAuthPssKb` | {'int': 433} |
| `websockifyPssKb` | {'int': 433} |
| `windowRouterPssKb` | {'int': 433} |
| `x11vncPssKb` | {'int': 433} |
| `xfcePanelPssKb` | {'int': 433} |
| `xfwm4PssKb` | {'int': 433} |
| `xvfbPssKb` | {'int': 433} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 91} |
| `kind` | {'str': 91} |
| `source` | {'str': 91} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=433 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
