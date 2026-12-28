# sandbox_telemetry_parse — 2026-12-28 20:37:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=425327 lines=614
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 274 |
| `process_role_sample` | 274 |
| `store_fuse_start` | 58 |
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
| `chromeBrowserPssKb` | {'int': 274} |
| `chromeGpuPssKb` | {'int': 274} |
| `chromeOtherPssKb` | {'int': 274} |
| `chromeProcesses` | {'int': 274} |
| `chromeProfiles` | {'int': 274} |
| `chromeRendererMaxPssKb` | {'int': 274} |
| `chromeRendererPssKb` | {'int': 274} |
| `chromeRenderers` | {'int': 274} |
| `chromeTabs` | {'int': 274} |
| `chromeTabsProbedProfiles` | {'int': 274} |
| `chromeUtilityPssKb` | {'int': 274} |
| `desktopPssKb` | {'int': 274} |
| `hostPssKb` | {'int': 274} |
| `initMode` | {'str': 274} |
| `kind` | {'str': 274} |
| `memAvailableKb` | {'int': 274} |
| `memTotalKb` | {'int': 274} |
| `memoryTuning` | {'bool': 274} |
| `otherPssKb` | {'int': 274} |
| `processes` | {'int': 274} |
| `pssFallbackProcesses` | {'int': 274} |
| `pssShmemKb` | {'int': 274} |
| `shmemKb` | {'int': 274} |
| `systemdProcesses` | {'int': 274} |
| `systemdPssKb` | {'int': 274} |
| `tmpfsDevShmKb` | {'int': 274} |
| `tmpfsOtherKb` | {'int': 274} |
| `tmpfsRunKb` | {'int': 274} |
| `tmpfsRunUserKb` | {'int': 274} |
| `tmpfsTailnetKb` | {'int': 274} |
| `tmpfsTotalUsedKb` | {'int': 274} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 274} |
| `boundedLogPssKb` | {'int': 274} |
| `boxNodeOtherPssKb` | {'int': 274} |
| `boxSystemPssKb` | {'int': 274} |
| `cookiePersistPssKb` | {'int': 274} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 274} |
| `desktopOtherPssKb` | {'int': 274} |
| `egressTunnelPssKb` | {'int': 274} |
| `execDaemonPrimaryPssKb` | {'int': 274} |
| `execDaemonWindowProcesses` | {'int': 274} |
| `execDaemonWindowPssKb` | {'int': 274} |
| `exitWatchPssKb` | {'int': 274} |
| `kind` | {'str': 274} |
| `memoryTuning` | {'bool': 274} |
| `memoryWatchPssKb` | {'int': 274} |
| `picomPssKb` | {'int': 274} |
| `playwrightServerPssKb` | {'int': 274} |
| `playwrightWorkerPssKb` | {'int': 274} |
| `sandHostPssKb` | {'int': 274} |
| `sessionSyncPssKb` | {'int': 274} |
| `storeFusePssKb` | {'int': 274} |
| `supervisorPssKb` | {'int': 274} |
| `systemdJournaldPssKb` | {'int': 274} |
| `systemdOtherPssKb` | {'int': 274} |
| `trustAnchorsPssKb` | {'int': 274} |
| `uaGovernorPssKb` | {'int': 274} |
| `unrecognizedNodeProcesses` | {'int': 274} |
| `unrecognizedNodePssKb` | {'int': 274} |
| `unrecognizedOtherPssKb` | {'int': 274} |
| `webBotAuthPssKb` | {'int': 274} |
| `websockifyPssKb` | {'int': 274} |
| `windowRouterPssKb` | {'int': 274} |
| `x11vncPssKb` | {'int': 274} |
| `xfcePanelPssKb` | {'int': 274} |
| `xfwm4PssKb` | {'int': 274} |
| `xvfbPssKb` | {'int': 274} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 58} |
| `kind` | {'str': 58} |
| `source` | {'str': 58} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=274 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
