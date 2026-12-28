# sandbox_telemetry_parse — 2026-12-28 22:10:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=523031 lines=754
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 337 |
| `process_role_sample` | 337 |
| `store_fuse_start` | 72 |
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
| `chromeBrowserPssKb` | {'int': 337} |
| `chromeGpuPssKb` | {'int': 337} |
| `chromeOtherPssKb` | {'int': 337} |
| `chromeProcesses` | {'int': 337} |
| `chromeProfiles` | {'int': 337} |
| `chromeRendererMaxPssKb` | {'int': 337} |
| `chromeRendererPssKb` | {'int': 337} |
| `chromeRenderers` | {'int': 337} |
| `chromeTabs` | {'int': 337} |
| `chromeTabsProbedProfiles` | {'int': 337} |
| `chromeUtilityPssKb` | {'int': 337} |
| `desktopPssKb` | {'int': 337} |
| `hostPssKb` | {'int': 337} |
| `initMode` | {'str': 337} |
| `kind` | {'str': 337} |
| `memAvailableKb` | {'int': 337} |
| `memTotalKb` | {'int': 337} |
| `memoryTuning` | {'bool': 337} |
| `otherPssKb` | {'int': 337} |
| `processes` | {'int': 337} |
| `pssFallbackProcesses` | {'int': 337} |
| `pssShmemKb` | {'int': 337} |
| `shmemKb` | {'int': 337} |
| `systemdProcesses` | {'int': 337} |
| `systemdPssKb` | {'int': 337} |
| `tmpfsDevShmKb` | {'int': 337} |
| `tmpfsOtherKb` | {'int': 337} |
| `tmpfsRunKb` | {'int': 337} |
| `tmpfsRunUserKb` | {'int': 337} |
| `tmpfsTailnetKb` | {'int': 337} |
| `tmpfsTotalUsedKb` | {'int': 337} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 337} |
| `boundedLogPssKb` | {'int': 337} |
| `boxNodeOtherPssKb` | {'int': 337} |
| `boxSystemPssKb` | {'int': 337} |
| `cookiePersistPssKb` | {'int': 337} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 337} |
| `desktopOtherPssKb` | {'int': 337} |
| `egressTunnelPssKb` | {'int': 337} |
| `execDaemonPrimaryPssKb` | {'int': 337} |
| `execDaemonWindowProcesses` | {'int': 337} |
| `execDaemonWindowPssKb` | {'int': 337} |
| `exitWatchPssKb` | {'int': 337} |
| `kind` | {'str': 337} |
| `memoryTuning` | {'bool': 337} |
| `memoryWatchPssKb` | {'int': 337} |
| `picomPssKb` | {'int': 337} |
| `playwrightServerPssKb` | {'int': 337} |
| `playwrightWorkerPssKb` | {'int': 337} |
| `sandHostPssKb` | {'int': 337} |
| `sessionSyncPssKb` | {'int': 337} |
| `storeFusePssKb` | {'int': 337} |
| `supervisorPssKb` | {'int': 337} |
| `systemdJournaldPssKb` | {'int': 337} |
| `systemdOtherPssKb` | {'int': 337} |
| `trustAnchorsPssKb` | {'int': 337} |
| `uaGovernorPssKb` | {'int': 337} |
| `unrecognizedNodeProcesses` | {'int': 337} |
| `unrecognizedNodePssKb` | {'int': 337} |
| `unrecognizedOtherPssKb` | {'int': 337} |
| `webBotAuthPssKb` | {'int': 337} |
| `websockifyPssKb` | {'int': 337} |
| `windowRouterPssKb` | {'int': 337} |
| `x11vncPssKb` | {'int': 337} |
| `xfcePanelPssKb` | {'int': 337} |
| `xfwm4PssKb` | {'int': 337} |
| `xvfbPssKb` | {'int': 337} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 72} |
| `kind` | {'str': 72} |
| `source` | {'str': 72} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=337 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
