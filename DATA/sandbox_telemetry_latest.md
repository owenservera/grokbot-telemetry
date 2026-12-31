# sandbox_telemetry_parse — 2026-12-31 20:57:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5180259 lines=7390
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3342 |
| `process_role_sample` | 3342 |
| `store_fuse_start` | 694 |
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
| `chromeBrowserPssKb` | {'int': 3342} |
| `chromeGpuPssKb` | {'int': 3342} |
| `chromeOtherPssKb` | {'int': 3342} |
| `chromeProcesses` | {'int': 3342} |
| `chromeProfiles` | {'int': 3342} |
| `chromeRendererMaxPssKb` | {'int': 3342} |
| `chromeRendererPssKb` | {'int': 3342} |
| `chromeRenderers` | {'int': 3342} |
| `chromeTabs` | {'int': 3342} |
| `chromeTabsProbedProfiles` | {'int': 3342} |
| `chromeUtilityPssKb` | {'int': 3342} |
| `desktopPssKb` | {'int': 3342} |
| `hostPssKb` | {'int': 3342} |
| `initMode` | {'str': 3342} |
| `kind` | {'str': 3342} |
| `memAvailableKb` | {'int': 3342} |
| `memTotalKb` | {'int': 3342} |
| `memoryTuning` | {'bool': 3342} |
| `otherPssKb` | {'int': 3342} |
| `processes` | {'int': 3342} |
| `pssFallbackProcesses` | {'int': 3342} |
| `pssShmemKb` | {'int': 3342} |
| `shmemKb` | {'int': 3342} |
| `systemdProcesses` | {'int': 3342} |
| `systemdPssKb` | {'int': 3342} |
| `tmpfsDevShmKb` | {'int': 3342} |
| `tmpfsOtherKb` | {'int': 3342} |
| `tmpfsRunKb` | {'int': 3342} |
| `tmpfsRunUserKb` | {'int': 3342} |
| `tmpfsTailnetKb` | {'int': 3342} |
| `tmpfsTotalUsedKb` | {'int': 3342} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3342} |
| `boundedLogPssKb` | {'int': 3342} |
| `boxNodeOtherPssKb` | {'int': 3342} |
| `boxSystemPssKb` | {'int': 3342} |
| `cookiePersistPssKb` | {'int': 3342} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3342} |
| `desktopOtherPssKb` | {'int': 3342} |
| `egressTunnelPssKb` | {'int': 3342} |
| `execDaemonPrimaryPssKb` | {'int': 3342} |
| `execDaemonWindowProcesses` | {'int': 3342} |
| `execDaemonWindowPssKb` | {'int': 3342} |
| `exitWatchPssKb` | {'int': 3342} |
| `kind` | {'str': 3342} |
| `memoryTuning` | {'bool': 3342} |
| `memoryWatchPssKb` | {'int': 3342} |
| `picomPssKb` | {'int': 3342} |
| `playwrightServerPssKb` | {'int': 3342} |
| `playwrightWorkerPssKb` | {'int': 3342} |
| `sandHostPssKb` | {'int': 3342} |
| `sessionSyncPssKb` | {'int': 3342} |
| `storeFusePssKb` | {'int': 3342} |
| `supervisorPssKb` | {'int': 3342} |
| `systemdJournaldPssKb` | {'int': 3342} |
| `systemdOtherPssKb` | {'int': 3342} |
| `trustAnchorsPssKb` | {'int': 3342} |
| `uaGovernorPssKb` | {'int': 3342} |
| `unrecognizedNodeProcesses` | {'int': 3342} |
| `unrecognizedNodePssKb` | {'int': 3342} |
| `unrecognizedOtherPssKb` | {'int': 3342} |
| `webBotAuthPssKb` | {'int': 3342} |
| `websockifyPssKb` | {'int': 3342} |
| `windowRouterPssKb` | {'int': 3342} |
| `x11vncPssKb` | {'int': 3342} |
| `xfcePanelPssKb` | {'int': 3342} |
| `xfwm4PssKb` | {'int': 3342} |
| `xvfbPssKb` | {'int': 3342} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 694} |
| `kind` | {'str': 694} |
| `source` | {'str': 694} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3342 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
