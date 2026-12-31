# sandbox_telemetry_parse — 2026-12-31 18:31:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5032640 lines=7175
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3247 |
| `process_role_sample` | 3247 |
| `store_fuse_start` | 669 |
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
| `chromeBrowserPssKb` | {'int': 3247} |
| `chromeGpuPssKb` | {'int': 3247} |
| `chromeOtherPssKb` | {'int': 3247} |
| `chromeProcesses` | {'int': 3247} |
| `chromeProfiles` | {'int': 3247} |
| `chromeRendererMaxPssKb` | {'int': 3247} |
| `chromeRendererPssKb` | {'int': 3247} |
| `chromeRenderers` | {'int': 3247} |
| `chromeTabs` | {'int': 3247} |
| `chromeTabsProbedProfiles` | {'int': 3247} |
| `chromeUtilityPssKb` | {'int': 3247} |
| `desktopPssKb` | {'int': 3247} |
| `hostPssKb` | {'int': 3247} |
| `initMode` | {'str': 3247} |
| `kind` | {'str': 3247} |
| `memAvailableKb` | {'int': 3247} |
| `memTotalKb` | {'int': 3247} |
| `memoryTuning` | {'bool': 3247} |
| `otherPssKb` | {'int': 3247} |
| `processes` | {'int': 3247} |
| `pssFallbackProcesses` | {'int': 3247} |
| `pssShmemKb` | {'int': 3247} |
| `shmemKb` | {'int': 3247} |
| `systemdProcesses` | {'int': 3247} |
| `systemdPssKb` | {'int': 3247} |
| `tmpfsDevShmKb` | {'int': 3247} |
| `tmpfsOtherKb` | {'int': 3247} |
| `tmpfsRunKb` | {'int': 3247} |
| `tmpfsRunUserKb` | {'int': 3247} |
| `tmpfsTailnetKb` | {'int': 3247} |
| `tmpfsTotalUsedKb` | {'int': 3247} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3247} |
| `boundedLogPssKb` | {'int': 3247} |
| `boxNodeOtherPssKb` | {'int': 3247} |
| `boxSystemPssKb` | {'int': 3247} |
| `cookiePersistPssKb` | {'int': 3247} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3247} |
| `desktopOtherPssKb` | {'int': 3247} |
| `egressTunnelPssKb` | {'int': 3247} |
| `execDaemonPrimaryPssKb` | {'int': 3247} |
| `execDaemonWindowProcesses` | {'int': 3247} |
| `execDaemonWindowPssKb` | {'int': 3247} |
| `exitWatchPssKb` | {'int': 3247} |
| `kind` | {'str': 3247} |
| `memoryTuning` | {'bool': 3247} |
| `memoryWatchPssKb` | {'int': 3247} |
| `picomPssKb` | {'int': 3247} |
| `playwrightServerPssKb` | {'int': 3247} |
| `playwrightWorkerPssKb` | {'int': 3247} |
| `sandHostPssKb` | {'int': 3247} |
| `sessionSyncPssKb` | {'int': 3247} |
| `storeFusePssKb` | {'int': 3247} |
| `supervisorPssKb` | {'int': 3247} |
| `systemdJournaldPssKb` | {'int': 3247} |
| `systemdOtherPssKb` | {'int': 3247} |
| `trustAnchorsPssKb` | {'int': 3247} |
| `uaGovernorPssKb` | {'int': 3247} |
| `unrecognizedNodeProcesses` | {'int': 3247} |
| `unrecognizedNodePssKb` | {'int': 3247} |
| `unrecognizedOtherPssKb` | {'int': 3247} |
| `webBotAuthPssKb` | {'int': 3247} |
| `websockifyPssKb` | {'int': 3247} |
| `windowRouterPssKb` | {'int': 3247} |
| `x11vncPssKb` | {'int': 3247} |
| `xfcePanelPssKb` | {'int': 3247} |
| `xfwm4PssKb` | {'int': 3247} |
| `xvfbPssKb` | {'int': 3247} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 669} |
| `kind` | {'str': 669} |
| `source` | {'str': 669} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3247 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
