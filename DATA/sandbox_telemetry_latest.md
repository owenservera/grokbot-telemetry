# sandbox_telemetry_parse — 2026-12-29 23:54:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2254290 lines=3204
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1455 |
| `process_role_sample` | 1455 |
| `store_fuse_start` | 286 |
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
| `chromeBrowserPssKb` | {'int': 1455} |
| `chromeGpuPssKb` | {'int': 1455} |
| `chromeOtherPssKb` | {'int': 1455} |
| `chromeProcesses` | {'int': 1455} |
| `chromeProfiles` | {'int': 1455} |
| `chromeRendererMaxPssKb` | {'int': 1455} |
| `chromeRendererPssKb` | {'int': 1455} |
| `chromeRenderers` | {'int': 1455} |
| `chromeTabs` | {'int': 1455} |
| `chromeTabsProbedProfiles` | {'int': 1455} |
| `chromeUtilityPssKb` | {'int': 1455} |
| `desktopPssKb` | {'int': 1455} |
| `hostPssKb` | {'int': 1455} |
| `initMode` | {'str': 1455} |
| `kind` | {'str': 1455} |
| `memAvailableKb` | {'int': 1455} |
| `memTotalKb` | {'int': 1455} |
| `memoryTuning` | {'bool': 1455} |
| `otherPssKb` | {'int': 1455} |
| `processes` | {'int': 1455} |
| `pssFallbackProcesses` | {'int': 1455} |
| `pssShmemKb` | {'int': 1455} |
| `shmemKb` | {'int': 1455} |
| `systemdProcesses` | {'int': 1455} |
| `systemdPssKb` | {'int': 1455} |
| `tmpfsDevShmKb` | {'int': 1455} |
| `tmpfsOtherKb` | {'int': 1455} |
| `tmpfsRunKb` | {'int': 1455} |
| `tmpfsRunUserKb` | {'int': 1455} |
| `tmpfsTailnetKb` | {'int': 1455} |
| `tmpfsTotalUsedKb` | {'int': 1455} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1455} |
| `boundedLogPssKb` | {'int': 1455} |
| `boxNodeOtherPssKb` | {'int': 1455} |
| `boxSystemPssKb` | {'int': 1455} |
| `cookiePersistPssKb` | {'int': 1455} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1455} |
| `desktopOtherPssKb` | {'int': 1455} |
| `egressTunnelPssKb` | {'int': 1455} |
| `execDaemonPrimaryPssKb` | {'int': 1455} |
| `execDaemonWindowProcesses` | {'int': 1455} |
| `execDaemonWindowPssKb` | {'int': 1455} |
| `exitWatchPssKb` | {'int': 1455} |
| `kind` | {'str': 1455} |
| `memoryTuning` | {'bool': 1455} |
| `memoryWatchPssKb` | {'int': 1455} |
| `picomPssKb` | {'int': 1455} |
| `playwrightServerPssKb` | {'int': 1455} |
| `playwrightWorkerPssKb` | {'int': 1455} |
| `sandHostPssKb` | {'int': 1455} |
| `sessionSyncPssKb` | {'int': 1455} |
| `storeFusePssKb` | {'int': 1455} |
| `supervisorPssKb` | {'int': 1455} |
| `systemdJournaldPssKb` | {'int': 1455} |
| `systemdOtherPssKb` | {'int': 1455} |
| `trustAnchorsPssKb` | {'int': 1455} |
| `uaGovernorPssKb` | {'int': 1455} |
| `unrecognizedNodeProcesses` | {'int': 1455} |
| `unrecognizedNodePssKb` | {'int': 1455} |
| `unrecognizedOtherPssKb` | {'int': 1455} |
| `webBotAuthPssKb` | {'int': 1455} |
| `websockifyPssKb` | {'int': 1455} |
| `windowRouterPssKb` | {'int': 1455} |
| `x11vncPssKb` | {'int': 1455} |
| `xfcePanelPssKb` | {'int': 1455} |
| `xfwm4PssKb` | {'int': 1455} |
| `xvfbPssKb` | {'int': 1455} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 286} |
| `kind` | {'str': 286} |
| `source` | {'str': 286} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1455 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
