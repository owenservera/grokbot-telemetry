# sandbox_telemetry_parse — 2026-12-31 09:39:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4455280 lines=6342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2875 |
| `process_role_sample` | 2875 |
| `store_fuse_start` | 580 |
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
| `chromeBrowserPssKb` | {'int': 2875} |
| `chromeGpuPssKb` | {'int': 2875} |
| `chromeOtherPssKb` | {'int': 2875} |
| `chromeProcesses` | {'int': 2875} |
| `chromeProfiles` | {'int': 2875} |
| `chromeRendererMaxPssKb` | {'int': 2875} |
| `chromeRendererPssKb` | {'int': 2875} |
| `chromeRenderers` | {'int': 2875} |
| `chromeTabs` | {'int': 2875} |
| `chromeTabsProbedProfiles` | {'int': 2875} |
| `chromeUtilityPssKb` | {'int': 2875} |
| `desktopPssKb` | {'int': 2875} |
| `hostPssKb` | {'int': 2875} |
| `initMode` | {'str': 2875} |
| `kind` | {'str': 2875} |
| `memAvailableKb` | {'int': 2875} |
| `memTotalKb` | {'int': 2875} |
| `memoryTuning` | {'bool': 2875} |
| `otherPssKb` | {'int': 2875} |
| `processes` | {'int': 2875} |
| `pssFallbackProcesses` | {'int': 2875} |
| `pssShmemKb` | {'int': 2875} |
| `shmemKb` | {'int': 2875} |
| `systemdProcesses` | {'int': 2875} |
| `systemdPssKb` | {'int': 2875} |
| `tmpfsDevShmKb` | {'int': 2875} |
| `tmpfsOtherKb` | {'int': 2875} |
| `tmpfsRunKb` | {'int': 2875} |
| `tmpfsRunUserKb` | {'int': 2875} |
| `tmpfsTailnetKb` | {'int': 2875} |
| `tmpfsTotalUsedKb` | {'int': 2875} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2875} |
| `boundedLogPssKb` | {'int': 2875} |
| `boxNodeOtherPssKb` | {'int': 2875} |
| `boxSystemPssKb` | {'int': 2875} |
| `cookiePersistPssKb` | {'int': 2875} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2875} |
| `desktopOtherPssKb` | {'int': 2875} |
| `egressTunnelPssKb` | {'int': 2875} |
| `execDaemonPrimaryPssKb` | {'int': 2875} |
| `execDaemonWindowProcesses` | {'int': 2875} |
| `execDaemonWindowPssKb` | {'int': 2875} |
| `exitWatchPssKb` | {'int': 2875} |
| `kind` | {'str': 2875} |
| `memoryTuning` | {'bool': 2875} |
| `memoryWatchPssKb` | {'int': 2875} |
| `picomPssKb` | {'int': 2875} |
| `playwrightServerPssKb` | {'int': 2875} |
| `playwrightWorkerPssKb` | {'int': 2875} |
| `sandHostPssKb` | {'int': 2875} |
| `sessionSyncPssKb` | {'int': 2875} |
| `storeFusePssKb` | {'int': 2875} |
| `supervisorPssKb` | {'int': 2875} |
| `systemdJournaldPssKb` | {'int': 2875} |
| `systemdOtherPssKb` | {'int': 2875} |
| `trustAnchorsPssKb` | {'int': 2875} |
| `uaGovernorPssKb` | {'int': 2875} |
| `unrecognizedNodeProcesses` | {'int': 2875} |
| `unrecognizedNodePssKb` | {'int': 2875} |
| `unrecognizedOtherPssKb` | {'int': 2875} |
| `webBotAuthPssKb` | {'int': 2875} |
| `websockifyPssKb` | {'int': 2875} |
| `windowRouterPssKb` | {'int': 2875} |
| `x11vncPssKb` | {'int': 2875} |
| `xfcePanelPssKb` | {'int': 2875} |
| `xfwm4PssKb` | {'int': 2875} |
| `xvfbPssKb` | {'int': 2875} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 580} |
| `kind` | {'str': 580} |
| `source` | {'str': 580} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2875 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
