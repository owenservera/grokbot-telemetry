# sandbox_telemetry_parse — 2026-12-30 09:49:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2918434 lines=4142
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1884 |
| `process_role_sample` | 1884 |
| `store_fuse_start` | 366 |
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
| `chromeBrowserPssKb` | {'int': 1884} |
| `chromeGpuPssKb` | {'int': 1884} |
| `chromeOtherPssKb` | {'int': 1884} |
| `chromeProcesses` | {'int': 1884} |
| `chromeProfiles` | {'int': 1884} |
| `chromeRendererMaxPssKb` | {'int': 1884} |
| `chromeRendererPssKb` | {'int': 1884} |
| `chromeRenderers` | {'int': 1884} |
| `chromeTabs` | {'int': 1884} |
| `chromeTabsProbedProfiles` | {'int': 1884} |
| `chromeUtilityPssKb` | {'int': 1884} |
| `desktopPssKb` | {'int': 1884} |
| `hostPssKb` | {'int': 1884} |
| `initMode` | {'str': 1884} |
| `kind` | {'str': 1884} |
| `memAvailableKb` | {'int': 1884} |
| `memTotalKb` | {'int': 1884} |
| `memoryTuning` | {'bool': 1884} |
| `otherPssKb` | {'int': 1884} |
| `processes` | {'int': 1884} |
| `pssFallbackProcesses` | {'int': 1884} |
| `pssShmemKb` | {'int': 1884} |
| `shmemKb` | {'int': 1884} |
| `systemdProcesses` | {'int': 1884} |
| `systemdPssKb` | {'int': 1884} |
| `tmpfsDevShmKb` | {'int': 1884} |
| `tmpfsOtherKb` | {'int': 1884} |
| `tmpfsRunKb` | {'int': 1884} |
| `tmpfsRunUserKb` | {'int': 1884} |
| `tmpfsTailnetKb` | {'int': 1884} |
| `tmpfsTotalUsedKb` | {'int': 1884} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1884} |
| `boundedLogPssKb` | {'int': 1884} |
| `boxNodeOtherPssKb` | {'int': 1884} |
| `boxSystemPssKb` | {'int': 1884} |
| `cookiePersistPssKb` | {'int': 1884} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1884} |
| `desktopOtherPssKb` | {'int': 1884} |
| `egressTunnelPssKb` | {'int': 1884} |
| `execDaemonPrimaryPssKb` | {'int': 1884} |
| `execDaemonWindowProcesses` | {'int': 1884} |
| `execDaemonWindowPssKb` | {'int': 1884} |
| `exitWatchPssKb` | {'int': 1884} |
| `kind` | {'str': 1884} |
| `memoryTuning` | {'bool': 1884} |
| `memoryWatchPssKb` | {'int': 1884} |
| `picomPssKb` | {'int': 1884} |
| `playwrightServerPssKb` | {'int': 1884} |
| `playwrightWorkerPssKb` | {'int': 1884} |
| `sandHostPssKb` | {'int': 1884} |
| `sessionSyncPssKb` | {'int': 1884} |
| `storeFusePssKb` | {'int': 1884} |
| `supervisorPssKb` | {'int': 1884} |
| `systemdJournaldPssKb` | {'int': 1884} |
| `systemdOtherPssKb` | {'int': 1884} |
| `trustAnchorsPssKb` | {'int': 1884} |
| `uaGovernorPssKb` | {'int': 1884} |
| `unrecognizedNodeProcesses` | {'int': 1884} |
| `unrecognizedNodePssKb` | {'int': 1884} |
| `unrecognizedOtherPssKb` | {'int': 1884} |
| `webBotAuthPssKb` | {'int': 1884} |
| `websockifyPssKb` | {'int': 1884} |
| `windowRouterPssKb` | {'int': 1884} |
| `x11vncPssKb` | {'int': 1884} |
| `xfcePanelPssKb` | {'int': 1884} |
| `xfwm4PssKb` | {'int': 1884} |
| `xvfbPssKb` | {'int': 1884} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 366} |
| `kind` | {'str': 366} |
| `source` | {'str': 366} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1884 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
