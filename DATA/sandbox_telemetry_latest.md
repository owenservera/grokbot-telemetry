# sandbox_telemetry_parse — 2026-12-29 19:42:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1969333 lines=2801
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1271 |
| `process_role_sample` | 1271 |
| `store_fuse_start` | 251 |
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
| `chromeBrowserPssKb` | {'int': 1271} |
| `chromeGpuPssKb` | {'int': 1271} |
| `chromeOtherPssKb` | {'int': 1271} |
| `chromeProcesses` | {'int': 1271} |
| `chromeProfiles` | {'int': 1271} |
| `chromeRendererMaxPssKb` | {'int': 1271} |
| `chromeRendererPssKb` | {'int': 1271} |
| `chromeRenderers` | {'int': 1271} |
| `chromeTabs` | {'int': 1271} |
| `chromeTabsProbedProfiles` | {'int': 1271} |
| `chromeUtilityPssKb` | {'int': 1271} |
| `desktopPssKb` | {'int': 1271} |
| `hostPssKb` | {'int': 1271} |
| `initMode` | {'str': 1271} |
| `kind` | {'str': 1271} |
| `memAvailableKb` | {'int': 1271} |
| `memTotalKb` | {'int': 1271} |
| `memoryTuning` | {'bool': 1271} |
| `otherPssKb` | {'int': 1271} |
| `processes` | {'int': 1271} |
| `pssFallbackProcesses` | {'int': 1271} |
| `pssShmemKb` | {'int': 1271} |
| `shmemKb` | {'int': 1271} |
| `systemdProcesses` | {'int': 1271} |
| `systemdPssKb` | {'int': 1271} |
| `tmpfsDevShmKb` | {'int': 1271} |
| `tmpfsOtherKb` | {'int': 1271} |
| `tmpfsRunKb` | {'int': 1271} |
| `tmpfsRunUserKb` | {'int': 1271} |
| `tmpfsTailnetKb` | {'int': 1271} |
| `tmpfsTotalUsedKb` | {'int': 1271} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1271} |
| `boundedLogPssKb` | {'int': 1271} |
| `boxNodeOtherPssKb` | {'int': 1271} |
| `boxSystemPssKb` | {'int': 1271} |
| `cookiePersistPssKb` | {'int': 1271} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1271} |
| `desktopOtherPssKb` | {'int': 1271} |
| `egressTunnelPssKb` | {'int': 1271} |
| `execDaemonPrimaryPssKb` | {'int': 1271} |
| `execDaemonWindowProcesses` | {'int': 1271} |
| `execDaemonWindowPssKb` | {'int': 1271} |
| `exitWatchPssKb` | {'int': 1271} |
| `kind` | {'str': 1271} |
| `memoryTuning` | {'bool': 1271} |
| `memoryWatchPssKb` | {'int': 1271} |
| `picomPssKb` | {'int': 1271} |
| `playwrightServerPssKb` | {'int': 1271} |
| `playwrightWorkerPssKb` | {'int': 1271} |
| `sandHostPssKb` | {'int': 1271} |
| `sessionSyncPssKb` | {'int': 1271} |
| `storeFusePssKb` | {'int': 1271} |
| `supervisorPssKb` | {'int': 1271} |
| `systemdJournaldPssKb` | {'int': 1271} |
| `systemdOtherPssKb` | {'int': 1271} |
| `trustAnchorsPssKb` | {'int': 1271} |
| `uaGovernorPssKb` | {'int': 1271} |
| `unrecognizedNodeProcesses` | {'int': 1271} |
| `unrecognizedNodePssKb` | {'int': 1271} |
| `unrecognizedOtherPssKb` | {'int': 1271} |
| `webBotAuthPssKb` | {'int': 1271} |
| `websockifyPssKb` | {'int': 1271} |
| `windowRouterPssKb` | {'int': 1271} |
| `x11vncPssKb` | {'int': 1271} |
| `xfcePanelPssKb` | {'int': 1271} |
| `xfwm4PssKb` | {'int': 1271} |
| `xvfbPssKb` | {'int': 1271} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 251} |
| `kind` | {'str': 251} |
| `source` | {'str': 251} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1271 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
