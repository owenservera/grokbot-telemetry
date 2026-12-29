# sandbox_telemetry_parse — 2026-12-29 23:12:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2204568 lines=3132
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1423 |
| `process_role_sample` | 1423 |
| `store_fuse_start` | 278 |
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
| `chromeBrowserPssKb` | {'int': 1423} |
| `chromeGpuPssKb` | {'int': 1423} |
| `chromeOtherPssKb` | {'int': 1423} |
| `chromeProcesses` | {'int': 1423} |
| `chromeProfiles` | {'int': 1423} |
| `chromeRendererMaxPssKb` | {'int': 1423} |
| `chromeRendererPssKb` | {'int': 1423} |
| `chromeRenderers` | {'int': 1423} |
| `chromeTabs` | {'int': 1423} |
| `chromeTabsProbedProfiles` | {'int': 1423} |
| `chromeUtilityPssKb` | {'int': 1423} |
| `desktopPssKb` | {'int': 1423} |
| `hostPssKb` | {'int': 1423} |
| `initMode` | {'str': 1423} |
| `kind` | {'str': 1423} |
| `memAvailableKb` | {'int': 1423} |
| `memTotalKb` | {'int': 1423} |
| `memoryTuning` | {'bool': 1423} |
| `otherPssKb` | {'int': 1423} |
| `processes` | {'int': 1423} |
| `pssFallbackProcesses` | {'int': 1423} |
| `pssShmemKb` | {'int': 1423} |
| `shmemKb` | {'int': 1423} |
| `systemdProcesses` | {'int': 1423} |
| `systemdPssKb` | {'int': 1423} |
| `tmpfsDevShmKb` | {'int': 1423} |
| `tmpfsOtherKb` | {'int': 1423} |
| `tmpfsRunKb` | {'int': 1423} |
| `tmpfsRunUserKb` | {'int': 1423} |
| `tmpfsTailnetKb` | {'int': 1423} |
| `tmpfsTotalUsedKb` | {'int': 1423} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1423} |
| `boundedLogPssKb` | {'int': 1423} |
| `boxNodeOtherPssKb` | {'int': 1423} |
| `boxSystemPssKb` | {'int': 1423} |
| `cookiePersistPssKb` | {'int': 1423} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1423} |
| `desktopOtherPssKb` | {'int': 1423} |
| `egressTunnelPssKb` | {'int': 1423} |
| `execDaemonPrimaryPssKb` | {'int': 1423} |
| `execDaemonWindowProcesses` | {'int': 1423} |
| `execDaemonWindowPssKb` | {'int': 1423} |
| `exitWatchPssKb` | {'int': 1423} |
| `kind` | {'str': 1423} |
| `memoryTuning` | {'bool': 1423} |
| `memoryWatchPssKb` | {'int': 1423} |
| `picomPssKb` | {'int': 1423} |
| `playwrightServerPssKb` | {'int': 1423} |
| `playwrightWorkerPssKb` | {'int': 1423} |
| `sandHostPssKb` | {'int': 1423} |
| `sessionSyncPssKb` | {'int': 1423} |
| `storeFusePssKb` | {'int': 1423} |
| `supervisorPssKb` | {'int': 1423} |
| `systemdJournaldPssKb` | {'int': 1423} |
| `systemdOtherPssKb` | {'int': 1423} |
| `trustAnchorsPssKb` | {'int': 1423} |
| `uaGovernorPssKb` | {'int': 1423} |
| `unrecognizedNodeProcesses` | {'int': 1423} |
| `unrecognizedNodePssKb` | {'int': 1423} |
| `unrecognizedOtherPssKb` | {'int': 1423} |
| `webBotAuthPssKb` | {'int': 1423} |
| `websockifyPssKb` | {'int': 1423} |
| `windowRouterPssKb` | {'int': 1423} |
| `x11vncPssKb` | {'int': 1423} |
| `xfcePanelPssKb` | {'int': 1423} |
| `xfwm4PssKb` | {'int': 1423} |
| `xvfbPssKb` | {'int': 1423} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 278} |
| `kind` | {'str': 278} |
| `source` | {'str': 278} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1423 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
