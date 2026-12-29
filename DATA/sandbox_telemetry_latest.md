# sandbox_telemetry_parse — 2026-12-29 12:09:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1472450 lines=2098
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 950 |
| `process_role_sample` | 950 |
| `store_fuse_start` | 190 |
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
| `chromeBrowserPssKb` | {'int': 950} |
| `chromeGpuPssKb` | {'int': 950} |
| `chromeOtherPssKb` | {'int': 950} |
| `chromeProcesses` | {'int': 950} |
| `chromeProfiles` | {'int': 950} |
| `chromeRendererMaxPssKb` | {'int': 950} |
| `chromeRendererPssKb` | {'int': 950} |
| `chromeRenderers` | {'int': 950} |
| `chromeTabs` | {'int': 950} |
| `chromeTabsProbedProfiles` | {'int': 950} |
| `chromeUtilityPssKb` | {'int': 950} |
| `desktopPssKb` | {'int': 950} |
| `hostPssKb` | {'int': 950} |
| `initMode` | {'str': 950} |
| `kind` | {'str': 950} |
| `memAvailableKb` | {'int': 950} |
| `memTotalKb` | {'int': 950} |
| `memoryTuning` | {'bool': 950} |
| `otherPssKb` | {'int': 950} |
| `processes` | {'int': 950} |
| `pssFallbackProcesses` | {'int': 950} |
| `pssShmemKb` | {'int': 950} |
| `shmemKb` | {'int': 950} |
| `systemdProcesses` | {'int': 950} |
| `systemdPssKb` | {'int': 950} |
| `tmpfsDevShmKb` | {'int': 950} |
| `tmpfsOtherKb` | {'int': 950} |
| `tmpfsRunKb` | {'int': 950} |
| `tmpfsRunUserKb` | {'int': 950} |
| `tmpfsTailnetKb` | {'int': 950} |
| `tmpfsTotalUsedKb` | {'int': 950} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 950} |
| `boundedLogPssKb` | {'int': 950} |
| `boxNodeOtherPssKb` | {'int': 950} |
| `boxSystemPssKb` | {'int': 950} |
| `cookiePersistPssKb` | {'int': 950} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 950} |
| `desktopOtherPssKb` | {'int': 950} |
| `egressTunnelPssKb` | {'int': 950} |
| `execDaemonPrimaryPssKb` | {'int': 950} |
| `execDaemonWindowProcesses` | {'int': 950} |
| `execDaemonWindowPssKb` | {'int': 950} |
| `exitWatchPssKb` | {'int': 950} |
| `kind` | {'str': 950} |
| `memoryTuning` | {'bool': 950} |
| `memoryWatchPssKb` | {'int': 950} |
| `picomPssKb` | {'int': 950} |
| `playwrightServerPssKb` | {'int': 950} |
| `playwrightWorkerPssKb` | {'int': 950} |
| `sandHostPssKb` | {'int': 950} |
| `sessionSyncPssKb` | {'int': 950} |
| `storeFusePssKb` | {'int': 950} |
| `supervisorPssKb` | {'int': 950} |
| `systemdJournaldPssKb` | {'int': 950} |
| `systemdOtherPssKb` | {'int': 950} |
| `trustAnchorsPssKb` | {'int': 950} |
| `uaGovernorPssKb` | {'int': 950} |
| `unrecognizedNodeProcesses` | {'int': 950} |
| `unrecognizedNodePssKb` | {'int': 950} |
| `unrecognizedOtherPssKb` | {'int': 950} |
| `webBotAuthPssKb` | {'int': 950} |
| `websockifyPssKb` | {'int': 950} |
| `windowRouterPssKb` | {'int': 950} |
| `x11vncPssKb` | {'int': 950} |
| `xfcePanelPssKb` | {'int': 950} |
| `xfwm4PssKb` | {'int': 950} |
| `xvfbPssKb` | {'int': 950} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 190} |
| `kind` | {'str': 190} |
| `source` | {'str': 190} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=950 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
