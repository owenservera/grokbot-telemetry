# sandbox_telemetry_parse — 2026-12-29 18:53:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1913634 lines=2723
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1235 |
| `process_role_sample` | 1235 |
| `store_fuse_start` | 245 |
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
| `chromeBrowserPssKb` | {'int': 1235} |
| `chromeGpuPssKb` | {'int': 1235} |
| `chromeOtherPssKb` | {'int': 1235} |
| `chromeProcesses` | {'int': 1235} |
| `chromeProfiles` | {'int': 1235} |
| `chromeRendererMaxPssKb` | {'int': 1235} |
| `chromeRendererPssKb` | {'int': 1235} |
| `chromeRenderers` | {'int': 1235} |
| `chromeTabs` | {'int': 1235} |
| `chromeTabsProbedProfiles` | {'int': 1235} |
| `chromeUtilityPssKb` | {'int': 1235} |
| `desktopPssKb` | {'int': 1235} |
| `hostPssKb` | {'int': 1235} |
| `initMode` | {'str': 1235} |
| `kind` | {'str': 1235} |
| `memAvailableKb` | {'int': 1235} |
| `memTotalKb` | {'int': 1235} |
| `memoryTuning` | {'bool': 1235} |
| `otherPssKb` | {'int': 1235} |
| `processes` | {'int': 1235} |
| `pssFallbackProcesses` | {'int': 1235} |
| `pssShmemKb` | {'int': 1235} |
| `shmemKb` | {'int': 1235} |
| `systemdProcesses` | {'int': 1235} |
| `systemdPssKb` | {'int': 1235} |
| `tmpfsDevShmKb` | {'int': 1235} |
| `tmpfsOtherKb` | {'int': 1235} |
| `tmpfsRunKb` | {'int': 1235} |
| `tmpfsRunUserKb` | {'int': 1235} |
| `tmpfsTailnetKb` | {'int': 1235} |
| `tmpfsTotalUsedKb` | {'int': 1235} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1235} |
| `boundedLogPssKb` | {'int': 1235} |
| `boxNodeOtherPssKb` | {'int': 1235} |
| `boxSystemPssKb` | {'int': 1235} |
| `cookiePersistPssKb` | {'int': 1235} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1235} |
| `desktopOtherPssKb` | {'int': 1235} |
| `egressTunnelPssKb` | {'int': 1235} |
| `execDaemonPrimaryPssKb` | {'int': 1235} |
| `execDaemonWindowProcesses` | {'int': 1235} |
| `execDaemonWindowPssKb` | {'int': 1235} |
| `exitWatchPssKb` | {'int': 1235} |
| `kind` | {'str': 1235} |
| `memoryTuning` | {'bool': 1235} |
| `memoryWatchPssKb` | {'int': 1235} |
| `picomPssKb` | {'int': 1235} |
| `playwrightServerPssKb` | {'int': 1235} |
| `playwrightWorkerPssKb` | {'int': 1235} |
| `sandHostPssKb` | {'int': 1235} |
| `sessionSyncPssKb` | {'int': 1235} |
| `storeFusePssKb` | {'int': 1235} |
| `supervisorPssKb` | {'int': 1235} |
| `systemdJournaldPssKb` | {'int': 1235} |
| `systemdOtherPssKb` | {'int': 1235} |
| `trustAnchorsPssKb` | {'int': 1235} |
| `uaGovernorPssKb` | {'int': 1235} |
| `unrecognizedNodeProcesses` | {'int': 1235} |
| `unrecognizedNodePssKb` | {'int': 1235} |
| `unrecognizedOtherPssKb` | {'int': 1235} |
| `webBotAuthPssKb` | {'int': 1235} |
| `websockifyPssKb` | {'int': 1235} |
| `windowRouterPssKb` | {'int': 1235} |
| `x11vncPssKb` | {'int': 1235} |
| `xfcePanelPssKb` | {'int': 1235} |
| `xfwm4PssKb` | {'int': 1235} |
| `xvfbPssKb` | {'int': 1235} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 245} |
| `kind` | {'str': 245} |
| `source` | {'str': 245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1235 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
