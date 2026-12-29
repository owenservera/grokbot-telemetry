# sandbox_telemetry_parse — 2026-12-29 17:24:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1811670 lines=2580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1168 |
| `process_role_sample` | 1168 |
| `store_fuse_start` | 236 |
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
| `chromeBrowserPssKb` | {'int': 1168} |
| `chromeGpuPssKb` | {'int': 1168} |
| `chromeOtherPssKb` | {'int': 1168} |
| `chromeProcesses` | {'int': 1168} |
| `chromeProfiles` | {'int': 1168} |
| `chromeRendererMaxPssKb` | {'int': 1168} |
| `chromeRendererPssKb` | {'int': 1168} |
| `chromeRenderers` | {'int': 1168} |
| `chromeTabs` | {'int': 1168} |
| `chromeTabsProbedProfiles` | {'int': 1168} |
| `chromeUtilityPssKb` | {'int': 1168} |
| `desktopPssKb` | {'int': 1168} |
| `hostPssKb` | {'int': 1168} |
| `initMode` | {'str': 1168} |
| `kind` | {'str': 1168} |
| `memAvailableKb` | {'int': 1168} |
| `memTotalKb` | {'int': 1168} |
| `memoryTuning` | {'bool': 1168} |
| `otherPssKb` | {'int': 1168} |
| `processes` | {'int': 1168} |
| `pssFallbackProcesses` | {'int': 1168} |
| `pssShmemKb` | {'int': 1168} |
| `shmemKb` | {'int': 1168} |
| `systemdProcesses` | {'int': 1168} |
| `systemdPssKb` | {'int': 1168} |
| `tmpfsDevShmKb` | {'int': 1168} |
| `tmpfsOtherKb` | {'int': 1168} |
| `tmpfsRunKb` | {'int': 1168} |
| `tmpfsRunUserKb` | {'int': 1168} |
| `tmpfsTailnetKb` | {'int': 1168} |
| `tmpfsTotalUsedKb` | {'int': 1168} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1168} |
| `boundedLogPssKb` | {'int': 1168} |
| `boxNodeOtherPssKb` | {'int': 1168} |
| `boxSystemPssKb` | {'int': 1168} |
| `cookiePersistPssKb` | {'int': 1168} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1168} |
| `desktopOtherPssKb` | {'int': 1168} |
| `egressTunnelPssKb` | {'int': 1168} |
| `execDaemonPrimaryPssKb` | {'int': 1168} |
| `execDaemonWindowProcesses` | {'int': 1168} |
| `execDaemonWindowPssKb` | {'int': 1168} |
| `exitWatchPssKb` | {'int': 1168} |
| `kind` | {'str': 1168} |
| `memoryTuning` | {'bool': 1168} |
| `memoryWatchPssKb` | {'int': 1168} |
| `picomPssKb` | {'int': 1168} |
| `playwrightServerPssKb` | {'int': 1168} |
| `playwrightWorkerPssKb` | {'int': 1168} |
| `sandHostPssKb` | {'int': 1168} |
| `sessionSyncPssKb` | {'int': 1168} |
| `storeFusePssKb` | {'int': 1168} |
| `supervisorPssKb` | {'int': 1168} |
| `systemdJournaldPssKb` | {'int': 1168} |
| `systemdOtherPssKb` | {'int': 1168} |
| `trustAnchorsPssKb` | {'int': 1168} |
| `uaGovernorPssKb` | {'int': 1168} |
| `unrecognizedNodeProcesses` | {'int': 1168} |
| `unrecognizedNodePssKb` | {'int': 1168} |
| `unrecognizedOtherPssKb` | {'int': 1168} |
| `webBotAuthPssKb` | {'int': 1168} |
| `websockifyPssKb` | {'int': 1168} |
| `windowRouterPssKb` | {'int': 1168} |
| `x11vncPssKb` | {'int': 1168} |
| `xfcePanelPssKb` | {'int': 1168} |
| `xfwm4PssKb` | {'int': 1168} |
| `xvfbPssKb` | {'int': 1168} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 236} |
| `kind` | {'str': 236} |
| `source` | {'str': 236} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1168 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
