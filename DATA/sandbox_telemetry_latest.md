# sandbox_telemetry_parse — 2026-12-28 18:30:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=284274 lines=413
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 183 |
| `process_role_sample` | 183 |
| `store_fuse_start` | 39 |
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
| `chromeBrowserPssKb` | {'int': 183} |
| `chromeGpuPssKb` | {'int': 183} |
| `chromeOtherPssKb` | {'int': 183} |
| `chromeProcesses` | {'int': 183} |
| `chromeProfiles` | {'int': 183} |
| `chromeRendererMaxPssKb` | {'int': 183} |
| `chromeRendererPssKb` | {'int': 183} |
| `chromeRenderers` | {'int': 183} |
| `chromeTabs` | {'int': 183} |
| `chromeTabsProbedProfiles` | {'int': 183} |
| `chromeUtilityPssKb` | {'int': 183} |
| `desktopPssKb` | {'int': 183} |
| `hostPssKb` | {'int': 183} |
| `initMode` | {'str': 183} |
| `kind` | {'str': 183} |
| `memAvailableKb` | {'int': 183} |
| `memTotalKb` | {'int': 183} |
| `memoryTuning` | {'bool': 183} |
| `otherPssKb` | {'int': 183} |
| `processes` | {'int': 183} |
| `pssFallbackProcesses` | {'int': 183} |
| `pssShmemKb` | {'int': 183} |
| `shmemKb` | {'int': 183} |
| `systemdProcesses` | {'int': 183} |
| `systemdPssKb` | {'int': 183} |
| `tmpfsDevShmKb` | {'int': 183} |
| `tmpfsOtherKb` | {'int': 183} |
| `tmpfsRunKb` | {'int': 183} |
| `tmpfsRunUserKb` | {'int': 183} |
| `tmpfsTailnetKb` | {'int': 183} |
| `tmpfsTotalUsedKb` | {'int': 183} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 183} |
| `boundedLogPssKb` | {'int': 183} |
| `boxNodeOtherPssKb` | {'int': 183} |
| `boxSystemPssKb` | {'int': 183} |
| `cookiePersistPssKb` | {'int': 183} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 183} |
| `desktopOtherPssKb` | {'int': 183} |
| `egressTunnelPssKb` | {'int': 183} |
| `execDaemonPrimaryPssKb` | {'int': 183} |
| `execDaemonWindowProcesses` | {'int': 183} |
| `execDaemonWindowPssKb` | {'int': 183} |
| `exitWatchPssKb` | {'int': 183} |
| `kind` | {'str': 183} |
| `memoryTuning` | {'bool': 183} |
| `memoryWatchPssKb` | {'int': 183} |
| `picomPssKb` | {'int': 183} |
| `playwrightServerPssKb` | {'int': 183} |
| `playwrightWorkerPssKb` | {'int': 183} |
| `sandHostPssKb` | {'int': 183} |
| `sessionSyncPssKb` | {'int': 183} |
| `storeFusePssKb` | {'int': 183} |
| `supervisorPssKb` | {'int': 183} |
| `systemdJournaldPssKb` | {'int': 183} |
| `systemdOtherPssKb` | {'int': 183} |
| `trustAnchorsPssKb` | {'int': 183} |
| `uaGovernorPssKb` | {'int': 183} |
| `unrecognizedNodeProcesses` | {'int': 183} |
| `unrecognizedNodePssKb` | {'int': 183} |
| `unrecognizedOtherPssKb` | {'int': 183} |
| `webBotAuthPssKb` | {'int': 183} |
| `websockifyPssKb` | {'int': 183} |
| `windowRouterPssKb` | {'int': 183} |
| `x11vncPssKb` | {'int': 183} |
| `xfcePanelPssKb` | {'int': 183} |
| `xfwm4PssKb` | {'int': 183} |
| `xvfbPssKb` | {'int': 183} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 39} |
| `kind` | {'str': 39} |
| `source` | {'str': 39} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=183 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
