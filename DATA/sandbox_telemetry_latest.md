# sandbox_telemetry_parse — 2026-12-29 23:31:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2229360 lines=3167
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1439 |
| `process_role_sample` | 1439 |
| `store_fuse_start` | 281 |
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
| `chromeBrowserPssKb` | {'int': 1439} |
| `chromeGpuPssKb` | {'int': 1439} |
| `chromeOtherPssKb` | {'int': 1439} |
| `chromeProcesses` | {'int': 1439} |
| `chromeProfiles` | {'int': 1439} |
| `chromeRendererMaxPssKb` | {'int': 1439} |
| `chromeRendererPssKb` | {'int': 1439} |
| `chromeRenderers` | {'int': 1439} |
| `chromeTabs` | {'int': 1439} |
| `chromeTabsProbedProfiles` | {'int': 1439} |
| `chromeUtilityPssKb` | {'int': 1439} |
| `desktopPssKb` | {'int': 1439} |
| `hostPssKb` | {'int': 1439} |
| `initMode` | {'str': 1439} |
| `kind` | {'str': 1439} |
| `memAvailableKb` | {'int': 1439} |
| `memTotalKb` | {'int': 1439} |
| `memoryTuning` | {'bool': 1439} |
| `otherPssKb` | {'int': 1439} |
| `processes` | {'int': 1439} |
| `pssFallbackProcesses` | {'int': 1439} |
| `pssShmemKb` | {'int': 1439} |
| `shmemKb` | {'int': 1439} |
| `systemdProcesses` | {'int': 1439} |
| `systemdPssKb` | {'int': 1439} |
| `tmpfsDevShmKb` | {'int': 1439} |
| `tmpfsOtherKb` | {'int': 1439} |
| `tmpfsRunKb` | {'int': 1439} |
| `tmpfsRunUserKb` | {'int': 1439} |
| `tmpfsTailnetKb` | {'int': 1439} |
| `tmpfsTotalUsedKb` | {'int': 1439} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1439} |
| `boundedLogPssKb` | {'int': 1439} |
| `boxNodeOtherPssKb` | {'int': 1439} |
| `boxSystemPssKb` | {'int': 1439} |
| `cookiePersistPssKb` | {'int': 1439} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1439} |
| `desktopOtherPssKb` | {'int': 1439} |
| `egressTunnelPssKb` | {'int': 1439} |
| `execDaemonPrimaryPssKb` | {'int': 1439} |
| `execDaemonWindowProcesses` | {'int': 1439} |
| `execDaemonWindowPssKb` | {'int': 1439} |
| `exitWatchPssKb` | {'int': 1439} |
| `kind` | {'str': 1439} |
| `memoryTuning` | {'bool': 1439} |
| `memoryWatchPssKb` | {'int': 1439} |
| `picomPssKb` | {'int': 1439} |
| `playwrightServerPssKb` | {'int': 1439} |
| `playwrightWorkerPssKb` | {'int': 1439} |
| `sandHostPssKb` | {'int': 1439} |
| `sessionSyncPssKb` | {'int': 1439} |
| `storeFusePssKb` | {'int': 1439} |
| `supervisorPssKb` | {'int': 1439} |
| `systemdJournaldPssKb` | {'int': 1439} |
| `systemdOtherPssKb` | {'int': 1439} |
| `trustAnchorsPssKb` | {'int': 1439} |
| `uaGovernorPssKb` | {'int': 1439} |
| `unrecognizedNodeProcesses` | {'int': 1439} |
| `unrecognizedNodePssKb` | {'int': 1439} |
| `unrecognizedOtherPssKb` | {'int': 1439} |
| `webBotAuthPssKb` | {'int': 1439} |
| `websockifyPssKb` | {'int': 1439} |
| `windowRouterPssKb` | {'int': 1439} |
| `x11vncPssKb` | {'int': 1439} |
| `xfcePanelPssKb` | {'int': 1439} |
| `xfwm4PssKb` | {'int': 1439} |
| `xvfbPssKb` | {'int': 1439} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 281} |
| `kind` | {'str': 281} |
| `source` | {'str': 281} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1439 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
