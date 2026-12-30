# sandbox_telemetry_parse — 2026-12-31 00:39:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3892148 lines=5533
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2512 |
| `process_role_sample` | 2512 |
| `store_fuse_start` | 497 |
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
| `chromeBrowserPssKb` | {'int': 2512} |
| `chromeGpuPssKb` | {'int': 2512} |
| `chromeOtherPssKb` | {'int': 2512} |
| `chromeProcesses` | {'int': 2512} |
| `chromeProfiles` | {'int': 2512} |
| `chromeRendererMaxPssKb` | {'int': 2512} |
| `chromeRendererPssKb` | {'int': 2512} |
| `chromeRenderers` | {'int': 2512} |
| `chromeTabs` | {'int': 2512} |
| `chromeTabsProbedProfiles` | {'int': 2512} |
| `chromeUtilityPssKb` | {'int': 2512} |
| `desktopPssKb` | {'int': 2512} |
| `hostPssKb` | {'int': 2512} |
| `initMode` | {'str': 2512} |
| `kind` | {'str': 2512} |
| `memAvailableKb` | {'int': 2512} |
| `memTotalKb` | {'int': 2512} |
| `memoryTuning` | {'bool': 2512} |
| `otherPssKb` | {'int': 2512} |
| `processes` | {'int': 2512} |
| `pssFallbackProcesses` | {'int': 2512} |
| `pssShmemKb` | {'int': 2512} |
| `shmemKb` | {'int': 2512} |
| `systemdProcesses` | {'int': 2512} |
| `systemdPssKb` | {'int': 2512} |
| `tmpfsDevShmKb` | {'int': 2512} |
| `tmpfsOtherKb` | {'int': 2512} |
| `tmpfsRunKb` | {'int': 2512} |
| `tmpfsRunUserKb` | {'int': 2512} |
| `tmpfsTailnetKb` | {'int': 2512} |
| `tmpfsTotalUsedKb` | {'int': 2512} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2512} |
| `boundedLogPssKb` | {'int': 2512} |
| `boxNodeOtherPssKb` | {'int': 2512} |
| `boxSystemPssKb` | {'int': 2512} |
| `cookiePersistPssKb` | {'int': 2512} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2512} |
| `desktopOtherPssKb` | {'int': 2512} |
| `egressTunnelPssKb` | {'int': 2512} |
| `execDaemonPrimaryPssKb` | {'int': 2512} |
| `execDaemonWindowProcesses` | {'int': 2512} |
| `execDaemonWindowPssKb` | {'int': 2512} |
| `exitWatchPssKb` | {'int': 2512} |
| `kind` | {'str': 2512} |
| `memoryTuning` | {'bool': 2512} |
| `memoryWatchPssKb` | {'int': 2512} |
| `picomPssKb` | {'int': 2512} |
| `playwrightServerPssKb` | {'int': 2512} |
| `playwrightWorkerPssKb` | {'int': 2512} |
| `sandHostPssKb` | {'int': 2512} |
| `sessionSyncPssKb` | {'int': 2512} |
| `storeFusePssKb` | {'int': 2512} |
| `supervisorPssKb` | {'int': 2512} |
| `systemdJournaldPssKb` | {'int': 2512} |
| `systemdOtherPssKb` | {'int': 2512} |
| `trustAnchorsPssKb` | {'int': 2512} |
| `uaGovernorPssKb` | {'int': 2512} |
| `unrecognizedNodeProcesses` | {'int': 2512} |
| `unrecognizedNodePssKb` | {'int': 2512} |
| `unrecognizedOtherPssKb` | {'int': 2512} |
| `webBotAuthPssKb` | {'int': 2512} |
| `websockifyPssKb` | {'int': 2512} |
| `windowRouterPssKb` | {'int': 2512} |
| `x11vncPssKb` | {'int': 2512} |
| `xfcePanelPssKb` | {'int': 2512} |
| `xfwm4PssKb` | {'int': 2512} |
| `xvfbPssKb` | {'int': 2512} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 497} |
| `kind` | {'str': 497} |
| `source` | {'str': 497} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2512 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
