# sandbox_telemetry_parse — 2026-12-31 23:11:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5322932 lines=7595
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3434 |
| `process_role_sample` | 3434 |
| `store_fuse_start` | 715 |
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
| `chromeBrowserPssKb` | {'int': 3434} |
| `chromeGpuPssKb` | {'int': 3434} |
| `chromeOtherPssKb` | {'int': 3434} |
| `chromeProcesses` | {'int': 3434} |
| `chromeProfiles` | {'int': 3434} |
| `chromeRendererMaxPssKb` | {'int': 3434} |
| `chromeRendererPssKb` | {'int': 3434} |
| `chromeRenderers` | {'int': 3434} |
| `chromeTabs` | {'int': 3434} |
| `chromeTabsProbedProfiles` | {'int': 3434} |
| `chromeUtilityPssKb` | {'int': 3434} |
| `desktopPssKb` | {'int': 3434} |
| `hostPssKb` | {'int': 3434} |
| `initMode` | {'str': 3434} |
| `kind` | {'str': 3434} |
| `memAvailableKb` | {'int': 3434} |
| `memTotalKb` | {'int': 3434} |
| `memoryTuning` | {'bool': 3434} |
| `otherPssKb` | {'int': 3434} |
| `processes` | {'int': 3434} |
| `pssFallbackProcesses` | {'int': 3434} |
| `pssShmemKb` | {'int': 3434} |
| `shmemKb` | {'int': 3434} |
| `systemdProcesses` | {'int': 3434} |
| `systemdPssKb` | {'int': 3434} |
| `tmpfsDevShmKb` | {'int': 3434} |
| `tmpfsOtherKb` | {'int': 3434} |
| `tmpfsRunKb` | {'int': 3434} |
| `tmpfsRunUserKb` | {'int': 3434} |
| `tmpfsTailnetKb` | {'int': 3434} |
| `tmpfsTotalUsedKb` | {'int': 3434} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3434} |
| `boundedLogPssKb` | {'int': 3434} |
| `boxNodeOtherPssKb` | {'int': 3434} |
| `boxSystemPssKb` | {'int': 3434} |
| `cookiePersistPssKb` | {'int': 3434} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3434} |
| `desktopOtherPssKb` | {'int': 3434} |
| `egressTunnelPssKb` | {'int': 3434} |
| `execDaemonPrimaryPssKb` | {'int': 3434} |
| `execDaemonWindowProcesses` | {'int': 3434} |
| `execDaemonWindowPssKb` | {'int': 3434} |
| `exitWatchPssKb` | {'int': 3434} |
| `kind` | {'str': 3434} |
| `memoryTuning` | {'bool': 3434} |
| `memoryWatchPssKb` | {'int': 3434} |
| `picomPssKb` | {'int': 3434} |
| `playwrightServerPssKb` | {'int': 3434} |
| `playwrightWorkerPssKb` | {'int': 3434} |
| `sandHostPssKb` | {'int': 3434} |
| `sessionSyncPssKb` | {'int': 3434} |
| `storeFusePssKb` | {'int': 3434} |
| `supervisorPssKb` | {'int': 3434} |
| `systemdJournaldPssKb` | {'int': 3434} |
| `systemdOtherPssKb` | {'int': 3434} |
| `trustAnchorsPssKb` | {'int': 3434} |
| `uaGovernorPssKb` | {'int': 3434} |
| `unrecognizedNodeProcesses` | {'int': 3434} |
| `unrecognizedNodePssKb` | {'int': 3434} |
| `unrecognizedOtherPssKb` | {'int': 3434} |
| `webBotAuthPssKb` | {'int': 3434} |
| `websockifyPssKb` | {'int': 3434} |
| `windowRouterPssKb` | {'int': 3434} |
| `x11vncPssKb` | {'int': 3434} |
| `xfcePanelPssKb` | {'int': 3434} |
| `xfwm4PssKb` | {'int': 3434} |
| `xvfbPssKb` | {'int': 3434} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 715} |
| `kind` | {'str': 715} |
| `source` | {'str': 715} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3434 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
