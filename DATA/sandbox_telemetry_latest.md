# sandbox_telemetry_parse — 2026-12-30 12:58:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3129013 lines=4439
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2020 |
| `process_role_sample` | 2020 |
| `store_fuse_start` | 391 |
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
| `chromeBrowserPssKb` | {'int': 2020} |
| `chromeGpuPssKb` | {'int': 2020} |
| `chromeOtherPssKb` | {'int': 2020} |
| `chromeProcesses` | {'int': 2020} |
| `chromeProfiles` | {'int': 2020} |
| `chromeRendererMaxPssKb` | {'int': 2020} |
| `chromeRendererPssKb` | {'int': 2020} |
| `chromeRenderers` | {'int': 2020} |
| `chromeTabs` | {'int': 2020} |
| `chromeTabsProbedProfiles` | {'int': 2020} |
| `chromeUtilityPssKb` | {'int': 2020} |
| `desktopPssKb` | {'int': 2020} |
| `hostPssKb` | {'int': 2020} |
| `initMode` | {'str': 2020} |
| `kind` | {'str': 2020} |
| `memAvailableKb` | {'int': 2020} |
| `memTotalKb` | {'int': 2020} |
| `memoryTuning` | {'bool': 2020} |
| `otherPssKb` | {'int': 2020} |
| `processes` | {'int': 2020} |
| `pssFallbackProcesses` | {'int': 2020} |
| `pssShmemKb` | {'int': 2020} |
| `shmemKb` | {'int': 2020} |
| `systemdProcesses` | {'int': 2020} |
| `systemdPssKb` | {'int': 2020} |
| `tmpfsDevShmKb` | {'int': 2020} |
| `tmpfsOtherKb` | {'int': 2020} |
| `tmpfsRunKb` | {'int': 2020} |
| `tmpfsRunUserKb` | {'int': 2020} |
| `tmpfsTailnetKb` | {'int': 2020} |
| `tmpfsTotalUsedKb` | {'int': 2020} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2020} |
| `boundedLogPssKb` | {'int': 2020} |
| `boxNodeOtherPssKb` | {'int': 2020} |
| `boxSystemPssKb` | {'int': 2020} |
| `cookiePersistPssKb` | {'int': 2020} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2020} |
| `desktopOtherPssKb` | {'int': 2020} |
| `egressTunnelPssKb` | {'int': 2020} |
| `execDaemonPrimaryPssKb` | {'int': 2020} |
| `execDaemonWindowProcesses` | {'int': 2020} |
| `execDaemonWindowPssKb` | {'int': 2020} |
| `exitWatchPssKb` | {'int': 2020} |
| `kind` | {'str': 2020} |
| `memoryTuning` | {'bool': 2020} |
| `memoryWatchPssKb` | {'int': 2020} |
| `picomPssKb` | {'int': 2020} |
| `playwrightServerPssKb` | {'int': 2020} |
| `playwrightWorkerPssKb` | {'int': 2020} |
| `sandHostPssKb` | {'int': 2020} |
| `sessionSyncPssKb` | {'int': 2020} |
| `storeFusePssKb` | {'int': 2020} |
| `supervisorPssKb` | {'int': 2020} |
| `systemdJournaldPssKb` | {'int': 2020} |
| `systemdOtherPssKb` | {'int': 2020} |
| `trustAnchorsPssKb` | {'int': 2020} |
| `uaGovernorPssKb` | {'int': 2020} |
| `unrecognizedNodeProcesses` | {'int': 2020} |
| `unrecognizedNodePssKb` | {'int': 2020} |
| `unrecognizedOtherPssKb` | {'int': 2020} |
| `webBotAuthPssKb` | {'int': 2020} |
| `websockifyPssKb` | {'int': 2020} |
| `windowRouterPssKb` | {'int': 2020} |
| `x11vncPssKb` | {'int': 2020} |
| `xfcePanelPssKb` | {'int': 2020} |
| `xfwm4PssKb` | {'int': 2020} |
| `xvfbPssKb` | {'int': 2020} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 391} |
| `kind` | {'str': 391} |
| `source` | {'str': 391} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2020 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
