# sandbox_telemetry_parse — 2026-12-29 14:00:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1581097 lines=2256
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1020 |
| `process_role_sample` | 1020 |
| `store_fuse_start` | 208 |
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
| `chromeBrowserPssKb` | {'int': 1020} |
| `chromeGpuPssKb` | {'int': 1020} |
| `chromeOtherPssKb` | {'int': 1020} |
| `chromeProcesses` | {'int': 1020} |
| `chromeProfiles` | {'int': 1020} |
| `chromeRendererMaxPssKb` | {'int': 1020} |
| `chromeRendererPssKb` | {'int': 1020} |
| `chromeRenderers` | {'int': 1020} |
| `chromeTabs` | {'int': 1020} |
| `chromeTabsProbedProfiles` | {'int': 1020} |
| `chromeUtilityPssKb` | {'int': 1020} |
| `desktopPssKb` | {'int': 1020} |
| `hostPssKb` | {'int': 1020} |
| `initMode` | {'str': 1020} |
| `kind` | {'str': 1020} |
| `memAvailableKb` | {'int': 1020} |
| `memTotalKb` | {'int': 1020} |
| `memoryTuning` | {'bool': 1020} |
| `otherPssKb` | {'int': 1020} |
| `processes` | {'int': 1020} |
| `pssFallbackProcesses` | {'int': 1020} |
| `pssShmemKb` | {'int': 1020} |
| `shmemKb` | {'int': 1020} |
| `systemdProcesses` | {'int': 1020} |
| `systemdPssKb` | {'int': 1020} |
| `tmpfsDevShmKb` | {'int': 1020} |
| `tmpfsOtherKb` | {'int': 1020} |
| `tmpfsRunKb` | {'int': 1020} |
| `tmpfsRunUserKb` | {'int': 1020} |
| `tmpfsTailnetKb` | {'int': 1020} |
| `tmpfsTotalUsedKb` | {'int': 1020} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1020} |
| `boundedLogPssKb` | {'int': 1020} |
| `boxNodeOtherPssKb` | {'int': 1020} |
| `boxSystemPssKb` | {'int': 1020} |
| `cookiePersistPssKb` | {'int': 1020} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1020} |
| `desktopOtherPssKb` | {'int': 1020} |
| `egressTunnelPssKb` | {'int': 1020} |
| `execDaemonPrimaryPssKb` | {'int': 1020} |
| `execDaemonWindowProcesses` | {'int': 1020} |
| `execDaemonWindowPssKb` | {'int': 1020} |
| `exitWatchPssKb` | {'int': 1020} |
| `kind` | {'str': 1020} |
| `memoryTuning` | {'bool': 1020} |
| `memoryWatchPssKb` | {'int': 1020} |
| `picomPssKb` | {'int': 1020} |
| `playwrightServerPssKb` | {'int': 1020} |
| `playwrightWorkerPssKb` | {'int': 1020} |
| `sandHostPssKb` | {'int': 1020} |
| `sessionSyncPssKb` | {'int': 1020} |
| `storeFusePssKb` | {'int': 1020} |
| `supervisorPssKb` | {'int': 1020} |
| `systemdJournaldPssKb` | {'int': 1020} |
| `systemdOtherPssKb` | {'int': 1020} |
| `trustAnchorsPssKb` | {'int': 1020} |
| `uaGovernorPssKb` | {'int': 1020} |
| `unrecognizedNodeProcesses` | {'int': 1020} |
| `unrecognizedNodePssKb` | {'int': 1020} |
| `unrecognizedOtherPssKb` | {'int': 1020} |
| `webBotAuthPssKb` | {'int': 1020} |
| `websockifyPssKb` | {'int': 1020} |
| `windowRouterPssKb` | {'int': 1020} |
| `x11vncPssKb` | {'int': 1020} |
| `xfcePanelPssKb` | {'int': 1020} |
| `xfwm4PssKb` | {'int': 1020} |
| `xvfbPssKb` | {'int': 1020} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 208} |
| `kind` | {'str': 208} |
| `source` | {'str': 208} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1020 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
