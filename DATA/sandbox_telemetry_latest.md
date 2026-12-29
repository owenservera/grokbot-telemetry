# sandbox_telemetry_parse — 2026-12-29 08:38:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1224885 lines=1749
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 790 |
| `process_role_sample` | 790 |
| `store_fuse_start` | 161 |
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
| `chromeBrowserPssKb` | {'int': 790} |
| `chromeGpuPssKb` | {'int': 790} |
| `chromeOtherPssKb` | {'int': 790} |
| `chromeProcesses` | {'int': 790} |
| `chromeProfiles` | {'int': 790} |
| `chromeRendererMaxPssKb` | {'int': 790} |
| `chromeRendererPssKb` | {'int': 790} |
| `chromeRenderers` | {'int': 790} |
| `chromeTabs` | {'int': 790} |
| `chromeTabsProbedProfiles` | {'int': 790} |
| `chromeUtilityPssKb` | {'int': 790} |
| `desktopPssKb` | {'int': 790} |
| `hostPssKb` | {'int': 790} |
| `initMode` | {'str': 790} |
| `kind` | {'str': 790} |
| `memAvailableKb` | {'int': 790} |
| `memTotalKb` | {'int': 790} |
| `memoryTuning` | {'bool': 790} |
| `otherPssKb` | {'int': 790} |
| `processes` | {'int': 790} |
| `pssFallbackProcesses` | {'int': 790} |
| `pssShmemKb` | {'int': 790} |
| `shmemKb` | {'int': 790} |
| `systemdProcesses` | {'int': 790} |
| `systemdPssKb` | {'int': 790} |
| `tmpfsDevShmKb` | {'int': 790} |
| `tmpfsOtherKb` | {'int': 790} |
| `tmpfsRunKb` | {'int': 790} |
| `tmpfsRunUserKb` | {'int': 790} |
| `tmpfsTailnetKb` | {'int': 790} |
| `tmpfsTotalUsedKb` | {'int': 790} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 790} |
| `boundedLogPssKb` | {'int': 790} |
| `boxNodeOtherPssKb` | {'int': 790} |
| `boxSystemPssKb` | {'int': 790} |
| `cookiePersistPssKb` | {'int': 790} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 790} |
| `desktopOtherPssKb` | {'int': 790} |
| `egressTunnelPssKb` | {'int': 790} |
| `execDaemonPrimaryPssKb` | {'int': 790} |
| `execDaemonWindowProcesses` | {'int': 790} |
| `execDaemonWindowPssKb` | {'int': 790} |
| `exitWatchPssKb` | {'int': 790} |
| `kind` | {'str': 790} |
| `memoryTuning` | {'bool': 790} |
| `memoryWatchPssKb` | {'int': 790} |
| `picomPssKb` | {'int': 790} |
| `playwrightServerPssKb` | {'int': 790} |
| `playwrightWorkerPssKb` | {'int': 790} |
| `sandHostPssKb` | {'int': 790} |
| `sessionSyncPssKb` | {'int': 790} |
| `storeFusePssKb` | {'int': 790} |
| `supervisorPssKb` | {'int': 790} |
| `systemdJournaldPssKb` | {'int': 790} |
| `systemdOtherPssKb` | {'int': 790} |
| `trustAnchorsPssKb` | {'int': 790} |
| `uaGovernorPssKb` | {'int': 790} |
| `unrecognizedNodeProcesses` | {'int': 790} |
| `unrecognizedNodePssKb` | {'int': 790} |
| `unrecognizedOtherPssKb` | {'int': 790} |
| `webBotAuthPssKb` | {'int': 790} |
| `websockifyPssKb` | {'int': 790} |
| `windowRouterPssKb` | {'int': 790} |
| `x11vncPssKb` | {'int': 790} |
| `xfcePanelPssKb` | {'int': 790} |
| `xfwm4PssKb` | {'int': 790} |
| `xvfbPssKb` | {'int': 790} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 161} |
| `kind` | {'str': 161} |
| `source` | {'str': 161} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=790 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
