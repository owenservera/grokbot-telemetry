# sandbox_telemetry_parse — 2026-12-31 15:10:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4824384 lines=6871
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3113 |
| `process_role_sample` | 3113 |
| `store_fuse_start` | 633 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3113} |
| `chromeGpuPssKb` | {'int': 3113} |
| `chromeOtherPssKb` | {'int': 3113} |
| `chromeProcesses` | {'int': 3113} |
| `chromeProfiles` | {'int': 3113} |
| `chromeRendererMaxPssKb` | {'int': 3113} |
| `chromeRendererPssKb` | {'int': 3113} |
| `chromeRenderers` | {'int': 3113} |
| `chromeTabs` | {'int': 3113} |
| `chromeTabsProbedProfiles` | {'int': 3113} |
| `chromeUtilityPssKb` | {'int': 3113} |
| `desktopPssKb` | {'int': 3113} |
| `hostPssKb` | {'int': 3113} |
| `initMode` | {'str': 3113} |
| `kind` | {'str': 3113} |
| `memAvailableKb` | {'int': 3113} |
| `memTotalKb` | {'int': 3113} |
| `memoryTuning` | {'bool': 3113} |
| `otherPssKb` | {'int': 3113} |
| `processes` | {'int': 3113} |
| `pssFallbackProcesses` | {'int': 3113} |
| `pssShmemKb` | {'int': 3113} |
| `shmemKb` | {'int': 3113} |
| `systemdProcesses` | {'int': 3113} |
| `systemdPssKb` | {'int': 3113} |
| `tmpfsDevShmKb` | {'int': 3113} |
| `tmpfsOtherKb` | {'int': 3113} |
| `tmpfsRunKb` | {'int': 3113} |
| `tmpfsRunUserKb` | {'int': 3113} |
| `tmpfsTailnetKb` | {'int': 3113} |
| `tmpfsTotalUsedKb` | {'int': 3113} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3113} |
| `boundedLogPssKb` | {'int': 3113} |
| `boxNodeOtherPssKb` | {'int': 3113} |
| `boxSystemPssKb` | {'int': 3113} |
| `cookiePersistPssKb` | {'int': 3113} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3113} |
| `desktopOtherPssKb` | {'int': 3113} |
| `egressTunnelPssKb` | {'int': 3113} |
| `execDaemonPrimaryPssKb` | {'int': 3113} |
| `execDaemonWindowProcesses` | {'int': 3113} |
| `execDaemonWindowPssKb` | {'int': 3113} |
| `exitWatchPssKb` | {'int': 3113} |
| `kind` | {'str': 3113} |
| `memoryTuning` | {'bool': 3113} |
| `memoryWatchPssKb` | {'int': 3113} |
| `picomPssKb` | {'int': 3113} |
| `playwrightServerPssKb` | {'int': 3113} |
| `playwrightWorkerPssKb` | {'int': 3113} |
| `sandHostPssKb` | {'int': 3113} |
| `sessionSyncPssKb` | {'int': 3113} |
| `storeFusePssKb` | {'int': 3113} |
| `supervisorPssKb` | {'int': 3113} |
| `systemdJournaldPssKb` | {'int': 3113} |
| `systemdOtherPssKb` | {'int': 3113} |
| `trustAnchorsPssKb` | {'int': 3113} |
| `uaGovernorPssKb` | {'int': 3113} |
| `unrecognizedNodeProcesses` | {'int': 3113} |
| `unrecognizedNodePssKb` | {'int': 3113} |
| `unrecognizedOtherPssKb` | {'int': 3113} |
| `webBotAuthPssKb` | {'int': 3113} |
| `websockifyPssKb` | {'int': 3113} |
| `windowRouterPssKb` | {'int': 3113} |
| `x11vncPssKb` | {'int': 3113} |
| `xfcePanelPssKb` | {'int': 3113} |
| `xfwm4PssKb` | {'int': 3113} |
| `xvfbPssKb` | {'int': 3113} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 633} |
| `kind` | {'str': 633} |
| `source` | {'str': 633} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3113 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
