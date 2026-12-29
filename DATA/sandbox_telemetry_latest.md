# sandbox_telemetry_parse — 2026-12-29 22:01:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2130283 lines=3027
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1375 |
| `process_role_sample` | 1375 |
| `store_fuse_start` | 269 |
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
| `chromeBrowserPssKb` | {'int': 1375} |
| `chromeGpuPssKb` | {'int': 1375} |
| `chromeOtherPssKb` | {'int': 1375} |
| `chromeProcesses` | {'int': 1375} |
| `chromeProfiles` | {'int': 1375} |
| `chromeRendererMaxPssKb` | {'int': 1375} |
| `chromeRendererPssKb` | {'int': 1375} |
| `chromeRenderers` | {'int': 1375} |
| `chromeTabs` | {'int': 1375} |
| `chromeTabsProbedProfiles` | {'int': 1375} |
| `chromeUtilityPssKb` | {'int': 1375} |
| `desktopPssKb` | {'int': 1375} |
| `hostPssKb` | {'int': 1375} |
| `initMode` | {'str': 1375} |
| `kind` | {'str': 1375} |
| `memAvailableKb` | {'int': 1375} |
| `memTotalKb` | {'int': 1375} |
| `memoryTuning` | {'bool': 1375} |
| `otherPssKb` | {'int': 1375} |
| `processes` | {'int': 1375} |
| `pssFallbackProcesses` | {'int': 1375} |
| `pssShmemKb` | {'int': 1375} |
| `shmemKb` | {'int': 1375} |
| `systemdProcesses` | {'int': 1375} |
| `systemdPssKb` | {'int': 1375} |
| `tmpfsDevShmKb` | {'int': 1375} |
| `tmpfsOtherKb` | {'int': 1375} |
| `tmpfsRunKb` | {'int': 1375} |
| `tmpfsRunUserKb` | {'int': 1375} |
| `tmpfsTailnetKb` | {'int': 1375} |
| `tmpfsTotalUsedKb` | {'int': 1375} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1375} |
| `boundedLogPssKb` | {'int': 1375} |
| `boxNodeOtherPssKb` | {'int': 1375} |
| `boxSystemPssKb` | {'int': 1375} |
| `cookiePersistPssKb` | {'int': 1375} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1375} |
| `desktopOtherPssKb` | {'int': 1375} |
| `egressTunnelPssKb` | {'int': 1375} |
| `execDaemonPrimaryPssKb` | {'int': 1375} |
| `execDaemonWindowProcesses` | {'int': 1375} |
| `execDaemonWindowPssKb` | {'int': 1375} |
| `exitWatchPssKb` | {'int': 1375} |
| `kind` | {'str': 1375} |
| `memoryTuning` | {'bool': 1375} |
| `memoryWatchPssKb` | {'int': 1375} |
| `picomPssKb` | {'int': 1375} |
| `playwrightServerPssKb` | {'int': 1375} |
| `playwrightWorkerPssKb` | {'int': 1375} |
| `sandHostPssKb` | {'int': 1375} |
| `sessionSyncPssKb` | {'int': 1375} |
| `storeFusePssKb` | {'int': 1375} |
| `supervisorPssKb` | {'int': 1375} |
| `systemdJournaldPssKb` | {'int': 1375} |
| `systemdOtherPssKb` | {'int': 1375} |
| `trustAnchorsPssKb` | {'int': 1375} |
| `uaGovernorPssKb` | {'int': 1375} |
| `unrecognizedNodeProcesses` | {'int': 1375} |
| `unrecognizedNodePssKb` | {'int': 1375} |
| `unrecognizedOtherPssKb` | {'int': 1375} |
| `webBotAuthPssKb` | {'int': 1375} |
| `websockifyPssKb` | {'int': 1375} |
| `windowRouterPssKb` | {'int': 1375} |
| `x11vncPssKb` | {'int': 1375} |
| `xfcePanelPssKb` | {'int': 1375} |
| `xfwm4PssKb` | {'int': 1375} |
| `xvfbPssKb` | {'int': 1375} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 269} |
| `kind` | {'str': 269} |
| `source` | {'str': 269} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1375 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
