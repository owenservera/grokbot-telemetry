# sandbox_telemetry_parse — 2026-12-31 18:38:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5037316 lines=7182
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3250 |
| `process_role_sample` | 3250 |
| `store_fuse_start` | 670 |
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
| `chromeBrowserPssKb` | {'int': 3250} |
| `chromeGpuPssKb` | {'int': 3250} |
| `chromeOtherPssKb` | {'int': 3250} |
| `chromeProcesses` | {'int': 3250} |
| `chromeProfiles` | {'int': 3250} |
| `chromeRendererMaxPssKb` | {'int': 3250} |
| `chromeRendererPssKb` | {'int': 3250} |
| `chromeRenderers` | {'int': 3250} |
| `chromeTabs` | {'int': 3250} |
| `chromeTabsProbedProfiles` | {'int': 3250} |
| `chromeUtilityPssKb` | {'int': 3250} |
| `desktopPssKb` | {'int': 3250} |
| `hostPssKb` | {'int': 3250} |
| `initMode` | {'str': 3250} |
| `kind` | {'str': 3250} |
| `memAvailableKb` | {'int': 3250} |
| `memTotalKb` | {'int': 3250} |
| `memoryTuning` | {'bool': 3250} |
| `otherPssKb` | {'int': 3250} |
| `processes` | {'int': 3250} |
| `pssFallbackProcesses` | {'int': 3250} |
| `pssShmemKb` | {'int': 3250} |
| `shmemKb` | {'int': 3250} |
| `systemdProcesses` | {'int': 3250} |
| `systemdPssKb` | {'int': 3250} |
| `tmpfsDevShmKb` | {'int': 3250} |
| `tmpfsOtherKb` | {'int': 3250} |
| `tmpfsRunKb` | {'int': 3250} |
| `tmpfsRunUserKb` | {'int': 3250} |
| `tmpfsTailnetKb` | {'int': 3250} |
| `tmpfsTotalUsedKb` | {'int': 3250} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3250} |
| `boundedLogPssKb` | {'int': 3250} |
| `boxNodeOtherPssKb` | {'int': 3250} |
| `boxSystemPssKb` | {'int': 3250} |
| `cookiePersistPssKb` | {'int': 3250} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3250} |
| `desktopOtherPssKb` | {'int': 3250} |
| `egressTunnelPssKb` | {'int': 3250} |
| `execDaemonPrimaryPssKb` | {'int': 3250} |
| `execDaemonWindowProcesses` | {'int': 3250} |
| `execDaemonWindowPssKb` | {'int': 3250} |
| `exitWatchPssKb` | {'int': 3250} |
| `kind` | {'str': 3250} |
| `memoryTuning` | {'bool': 3250} |
| `memoryWatchPssKb` | {'int': 3250} |
| `picomPssKb` | {'int': 3250} |
| `playwrightServerPssKb` | {'int': 3250} |
| `playwrightWorkerPssKb` | {'int': 3250} |
| `sandHostPssKb` | {'int': 3250} |
| `sessionSyncPssKb` | {'int': 3250} |
| `storeFusePssKb` | {'int': 3250} |
| `supervisorPssKb` | {'int': 3250} |
| `systemdJournaldPssKb` | {'int': 3250} |
| `systemdOtherPssKb` | {'int': 3250} |
| `trustAnchorsPssKb` | {'int': 3250} |
| `uaGovernorPssKb` | {'int': 3250} |
| `unrecognizedNodeProcesses` | {'int': 3250} |
| `unrecognizedNodePssKb` | {'int': 3250} |
| `unrecognizedOtherPssKb` | {'int': 3250} |
| `webBotAuthPssKb` | {'int': 3250} |
| `websockifyPssKb` | {'int': 3250} |
| `windowRouterPssKb` | {'int': 3250} |
| `x11vncPssKb` | {'int': 3250} |
| `xfcePanelPssKb` | {'int': 3250} |
| `xfwm4PssKb` | {'int': 3250} |
| `xvfbPssKb` | {'int': 3250} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 670} |
| `kind` | {'str': 670} |
| `source` | {'str': 670} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3250 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
