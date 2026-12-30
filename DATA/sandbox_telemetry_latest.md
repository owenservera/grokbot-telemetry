# sandbox_telemetry_parse — 2026-12-30 03:27:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2483449 lines=3528
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1603 |
| `process_role_sample` | 1603 |
| `store_fuse_start` | 314 |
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
| `chromeBrowserPssKb` | {'int': 1603} |
| `chromeGpuPssKb` | {'int': 1603} |
| `chromeOtherPssKb` | {'int': 1603} |
| `chromeProcesses` | {'int': 1603} |
| `chromeProfiles` | {'int': 1603} |
| `chromeRendererMaxPssKb` | {'int': 1603} |
| `chromeRendererPssKb` | {'int': 1603} |
| `chromeRenderers` | {'int': 1603} |
| `chromeTabs` | {'int': 1603} |
| `chromeTabsProbedProfiles` | {'int': 1603} |
| `chromeUtilityPssKb` | {'int': 1603} |
| `desktopPssKb` | {'int': 1603} |
| `hostPssKb` | {'int': 1603} |
| `initMode` | {'str': 1603} |
| `kind` | {'str': 1603} |
| `memAvailableKb` | {'int': 1603} |
| `memTotalKb` | {'int': 1603} |
| `memoryTuning` | {'bool': 1603} |
| `otherPssKb` | {'int': 1603} |
| `processes` | {'int': 1603} |
| `pssFallbackProcesses` | {'int': 1603} |
| `pssShmemKb` | {'int': 1603} |
| `shmemKb` | {'int': 1603} |
| `systemdProcesses` | {'int': 1603} |
| `systemdPssKb` | {'int': 1603} |
| `tmpfsDevShmKb` | {'int': 1603} |
| `tmpfsOtherKb` | {'int': 1603} |
| `tmpfsRunKb` | {'int': 1603} |
| `tmpfsRunUserKb` | {'int': 1603} |
| `tmpfsTailnetKb` | {'int': 1603} |
| `tmpfsTotalUsedKb` | {'int': 1603} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1603} |
| `boundedLogPssKb` | {'int': 1603} |
| `boxNodeOtherPssKb` | {'int': 1603} |
| `boxSystemPssKb` | {'int': 1603} |
| `cookiePersistPssKb` | {'int': 1603} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1603} |
| `desktopOtherPssKb` | {'int': 1603} |
| `egressTunnelPssKb` | {'int': 1603} |
| `execDaemonPrimaryPssKb` | {'int': 1603} |
| `execDaemonWindowProcesses` | {'int': 1603} |
| `execDaemonWindowPssKb` | {'int': 1603} |
| `exitWatchPssKb` | {'int': 1603} |
| `kind` | {'str': 1603} |
| `memoryTuning` | {'bool': 1603} |
| `memoryWatchPssKb` | {'int': 1603} |
| `picomPssKb` | {'int': 1603} |
| `playwrightServerPssKb` | {'int': 1603} |
| `playwrightWorkerPssKb` | {'int': 1603} |
| `sandHostPssKb` | {'int': 1603} |
| `sessionSyncPssKb` | {'int': 1603} |
| `storeFusePssKb` | {'int': 1603} |
| `supervisorPssKb` | {'int': 1603} |
| `systemdJournaldPssKb` | {'int': 1603} |
| `systemdOtherPssKb` | {'int': 1603} |
| `trustAnchorsPssKb` | {'int': 1603} |
| `uaGovernorPssKb` | {'int': 1603} |
| `unrecognizedNodeProcesses` | {'int': 1603} |
| `unrecognizedNodePssKb` | {'int': 1603} |
| `unrecognizedOtherPssKb` | {'int': 1603} |
| `webBotAuthPssKb` | {'int': 1603} |
| `websockifyPssKb` | {'int': 1603} |
| `windowRouterPssKb` | {'int': 1603} |
| `x11vncPssKb` | {'int': 1603} |
| `xfcePanelPssKb` | {'int': 1603} |
| `xfwm4PssKb` | {'int': 1603} |
| `xvfbPssKb` | {'int': 1603} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 314} |
| `kind` | {'str': 314} |
| `source` | {'str': 314} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1603 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
