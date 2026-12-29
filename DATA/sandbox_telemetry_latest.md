# sandbox_telemetry_parse — 2026-12-29 18:43:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1898297 lines=2703
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1225 |
| `process_role_sample` | 1225 |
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
| `chromeBrowserPssKb` | {'int': 1225} |
| `chromeGpuPssKb` | {'int': 1225} |
| `chromeOtherPssKb` | {'int': 1225} |
| `chromeProcesses` | {'int': 1225} |
| `chromeProfiles` | {'int': 1225} |
| `chromeRendererMaxPssKb` | {'int': 1225} |
| `chromeRendererPssKb` | {'int': 1225} |
| `chromeRenderers` | {'int': 1225} |
| `chromeTabs` | {'int': 1225} |
| `chromeTabsProbedProfiles` | {'int': 1225} |
| `chromeUtilityPssKb` | {'int': 1225} |
| `desktopPssKb` | {'int': 1225} |
| `hostPssKb` | {'int': 1225} |
| `initMode` | {'str': 1225} |
| `kind` | {'str': 1225} |
| `memAvailableKb` | {'int': 1225} |
| `memTotalKb` | {'int': 1225} |
| `memoryTuning` | {'bool': 1225} |
| `otherPssKb` | {'int': 1225} |
| `processes` | {'int': 1225} |
| `pssFallbackProcesses` | {'int': 1225} |
| `pssShmemKb` | {'int': 1225} |
| `shmemKb` | {'int': 1225} |
| `systemdProcesses` | {'int': 1225} |
| `systemdPssKb` | {'int': 1225} |
| `tmpfsDevShmKb` | {'int': 1225} |
| `tmpfsOtherKb` | {'int': 1225} |
| `tmpfsRunKb` | {'int': 1225} |
| `tmpfsRunUserKb` | {'int': 1225} |
| `tmpfsTailnetKb` | {'int': 1225} |
| `tmpfsTotalUsedKb` | {'int': 1225} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1225} |
| `boundedLogPssKb` | {'int': 1225} |
| `boxNodeOtherPssKb` | {'int': 1225} |
| `boxSystemPssKb` | {'int': 1225} |
| `cookiePersistPssKb` | {'int': 1225} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1225} |
| `desktopOtherPssKb` | {'int': 1225} |
| `egressTunnelPssKb` | {'int': 1225} |
| `execDaemonPrimaryPssKb` | {'int': 1225} |
| `execDaemonWindowProcesses` | {'int': 1225} |
| `execDaemonWindowPssKb` | {'int': 1225} |
| `exitWatchPssKb` | {'int': 1225} |
| `kind` | {'str': 1225} |
| `memoryTuning` | {'bool': 1225} |
| `memoryWatchPssKb` | {'int': 1225} |
| `picomPssKb` | {'int': 1225} |
| `playwrightServerPssKb` | {'int': 1225} |
| `playwrightWorkerPssKb` | {'int': 1225} |
| `sandHostPssKb` | {'int': 1225} |
| `sessionSyncPssKb` | {'int': 1225} |
| `storeFusePssKb` | {'int': 1225} |
| `supervisorPssKb` | {'int': 1225} |
| `systemdJournaldPssKb` | {'int': 1225} |
| `systemdOtherPssKb` | {'int': 1225} |
| `trustAnchorsPssKb` | {'int': 1225} |
| `uaGovernorPssKb` | {'int': 1225} |
| `unrecognizedNodeProcesses` | {'int': 1225} |
| `unrecognizedNodePssKb` | {'int': 1225} |
| `unrecognizedOtherPssKb` | {'int': 1225} |
| `webBotAuthPssKb` | {'int': 1225} |
| `websockifyPssKb` | {'int': 1225} |
| `windowRouterPssKb` | {'int': 1225} |
| `x11vncPssKb` | {'int': 1225} |
| `xfcePanelPssKb` | {'int': 1225} |
| `xfwm4PssKb` | {'int': 1225} |
| `xvfbPssKb` | {'int': 1225} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 245} |
| `kind` | {'str': 245} |
| `source` | {'str': 245} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1225 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
