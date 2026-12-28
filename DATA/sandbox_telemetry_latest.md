# sandbox_telemetry_parse — 2026-12-28 22:49:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=574124 lines=826
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 370 |
| `process_role_sample` | 370 |
| `store_fuse_start` | 78 |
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
| `chromeBrowserPssKb` | {'int': 370} |
| `chromeGpuPssKb` | {'int': 370} |
| `chromeOtherPssKb` | {'int': 370} |
| `chromeProcesses` | {'int': 370} |
| `chromeProfiles` | {'int': 370} |
| `chromeRendererMaxPssKb` | {'int': 370} |
| `chromeRendererPssKb` | {'int': 370} |
| `chromeRenderers` | {'int': 370} |
| `chromeTabs` | {'int': 370} |
| `chromeTabsProbedProfiles` | {'int': 370} |
| `chromeUtilityPssKb` | {'int': 370} |
| `desktopPssKb` | {'int': 370} |
| `hostPssKb` | {'int': 370} |
| `initMode` | {'str': 370} |
| `kind` | {'str': 370} |
| `memAvailableKb` | {'int': 370} |
| `memTotalKb` | {'int': 370} |
| `memoryTuning` | {'bool': 370} |
| `otherPssKb` | {'int': 370} |
| `processes` | {'int': 370} |
| `pssFallbackProcesses` | {'int': 370} |
| `pssShmemKb` | {'int': 370} |
| `shmemKb` | {'int': 370} |
| `systemdProcesses` | {'int': 370} |
| `systemdPssKb` | {'int': 370} |
| `tmpfsDevShmKb` | {'int': 370} |
| `tmpfsOtherKb` | {'int': 370} |
| `tmpfsRunKb` | {'int': 370} |
| `tmpfsRunUserKb` | {'int': 370} |
| `tmpfsTailnetKb` | {'int': 370} |
| `tmpfsTotalUsedKb` | {'int': 370} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 370} |
| `boundedLogPssKb` | {'int': 370} |
| `boxNodeOtherPssKb` | {'int': 370} |
| `boxSystemPssKb` | {'int': 370} |
| `cookiePersistPssKb` | {'int': 370} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 370} |
| `desktopOtherPssKb` | {'int': 370} |
| `egressTunnelPssKb` | {'int': 370} |
| `execDaemonPrimaryPssKb` | {'int': 370} |
| `execDaemonWindowProcesses` | {'int': 370} |
| `execDaemonWindowPssKb` | {'int': 370} |
| `exitWatchPssKb` | {'int': 370} |
| `kind` | {'str': 370} |
| `memoryTuning` | {'bool': 370} |
| `memoryWatchPssKb` | {'int': 370} |
| `picomPssKb` | {'int': 370} |
| `playwrightServerPssKb` | {'int': 370} |
| `playwrightWorkerPssKb` | {'int': 370} |
| `sandHostPssKb` | {'int': 370} |
| `sessionSyncPssKb` | {'int': 370} |
| `storeFusePssKb` | {'int': 370} |
| `supervisorPssKb` | {'int': 370} |
| `systemdJournaldPssKb` | {'int': 370} |
| `systemdOtherPssKb` | {'int': 370} |
| `trustAnchorsPssKb` | {'int': 370} |
| `uaGovernorPssKb` | {'int': 370} |
| `unrecognizedNodeProcesses` | {'int': 370} |
| `unrecognizedNodePssKb` | {'int': 370} |
| `unrecognizedOtherPssKb` | {'int': 370} |
| `webBotAuthPssKb` | {'int': 370} |
| `websockifyPssKb` | {'int': 370} |
| `windowRouterPssKb` | {'int': 370} |
| `x11vncPssKb` | {'int': 370} |
| `xfcePanelPssKb` | {'int': 370} |
| `xfwm4PssKb` | {'int': 370} |
| `xvfbPssKb` | {'int': 370} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 78} |
| `kind` | {'str': 78} |
| `source` | {'str': 78} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=370 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
