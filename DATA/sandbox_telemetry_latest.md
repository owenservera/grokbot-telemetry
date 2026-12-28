# sandbox_telemetry_parse — 2026-12-28 19:48:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=366490 lines=531
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 236 |
| `process_role_sample` | 236 |
| `store_fuse_start` | 51 |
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
| `chromeBrowserPssKb` | {'int': 236} |
| `chromeGpuPssKb` | {'int': 236} |
| `chromeOtherPssKb` | {'int': 236} |
| `chromeProcesses` | {'int': 236} |
| `chromeProfiles` | {'int': 236} |
| `chromeRendererMaxPssKb` | {'int': 236} |
| `chromeRendererPssKb` | {'int': 236} |
| `chromeRenderers` | {'int': 236} |
| `chromeTabs` | {'int': 236} |
| `chromeTabsProbedProfiles` | {'int': 236} |
| `chromeUtilityPssKb` | {'int': 236} |
| `desktopPssKb` | {'int': 236} |
| `hostPssKb` | {'int': 236} |
| `initMode` | {'str': 236} |
| `kind` | {'str': 236} |
| `memAvailableKb` | {'int': 236} |
| `memTotalKb` | {'int': 236} |
| `memoryTuning` | {'bool': 236} |
| `otherPssKb` | {'int': 236} |
| `processes` | {'int': 236} |
| `pssFallbackProcesses` | {'int': 236} |
| `pssShmemKb` | {'int': 236} |
| `shmemKb` | {'int': 236} |
| `systemdProcesses` | {'int': 236} |
| `systemdPssKb` | {'int': 236} |
| `tmpfsDevShmKb` | {'int': 236} |
| `tmpfsOtherKb` | {'int': 236} |
| `tmpfsRunKb` | {'int': 236} |
| `tmpfsRunUserKb` | {'int': 236} |
| `tmpfsTailnetKb` | {'int': 236} |
| `tmpfsTotalUsedKb` | {'int': 236} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 236} |
| `boundedLogPssKb` | {'int': 236} |
| `boxNodeOtherPssKb` | {'int': 236} |
| `boxSystemPssKb` | {'int': 236} |
| `cookiePersistPssKb` | {'int': 236} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 236} |
| `desktopOtherPssKb` | {'int': 236} |
| `egressTunnelPssKb` | {'int': 236} |
| `execDaemonPrimaryPssKb` | {'int': 236} |
| `execDaemonWindowProcesses` | {'int': 236} |
| `execDaemonWindowPssKb` | {'int': 236} |
| `exitWatchPssKb` | {'int': 236} |
| `kind` | {'str': 236} |
| `memoryTuning` | {'bool': 236} |
| `memoryWatchPssKb` | {'int': 236} |
| `picomPssKb` | {'int': 236} |
| `playwrightServerPssKb` | {'int': 236} |
| `playwrightWorkerPssKb` | {'int': 236} |
| `sandHostPssKb` | {'int': 236} |
| `sessionSyncPssKb` | {'int': 236} |
| `storeFusePssKb` | {'int': 236} |
| `supervisorPssKb` | {'int': 236} |
| `systemdJournaldPssKb` | {'int': 236} |
| `systemdOtherPssKb` | {'int': 236} |
| `trustAnchorsPssKb` | {'int': 236} |
| `uaGovernorPssKb` | {'int': 236} |
| `unrecognizedNodeProcesses` | {'int': 236} |
| `unrecognizedNodePssKb` | {'int': 236} |
| `unrecognizedOtherPssKb` | {'int': 236} |
| `webBotAuthPssKb` | {'int': 236} |
| `websockifyPssKb` | {'int': 236} |
| `windowRouterPssKb` | {'int': 236} |
| `x11vncPssKb` | {'int': 236} |
| `xfcePanelPssKb` | {'int': 236} |
| `xfwm4PssKb` | {'int': 236} |
| `xvfbPssKb` | {'int': 236} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 51} |
| `kind` | {'str': 51} |
| `source` | {'str': 51} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=236 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
