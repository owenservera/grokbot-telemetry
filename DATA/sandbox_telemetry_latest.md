# sandbox_telemetry_parse — 2026-12-28 18:07:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=259299 lines=375
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 167 |
| `process_role_sample` | 167 |
| `store_fuse_start` | 33 |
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
| `chromeBrowserPssKb` | {'int': 167} |
| `chromeGpuPssKb` | {'int': 167} |
| `chromeOtherPssKb` | {'int': 167} |
| `chromeProcesses` | {'int': 167} |
| `chromeProfiles` | {'int': 167} |
| `chromeRendererMaxPssKb` | {'int': 167} |
| `chromeRendererPssKb` | {'int': 167} |
| `chromeRenderers` | {'int': 167} |
| `chromeTabs` | {'int': 167} |
| `chromeTabsProbedProfiles` | {'int': 167} |
| `chromeUtilityPssKb` | {'int': 167} |
| `desktopPssKb` | {'int': 167} |
| `hostPssKb` | {'int': 167} |
| `initMode` | {'str': 167} |
| `kind` | {'str': 167} |
| `memAvailableKb` | {'int': 167} |
| `memTotalKb` | {'int': 167} |
| `memoryTuning` | {'bool': 167} |
| `otherPssKb` | {'int': 167} |
| `processes` | {'int': 167} |
| `pssFallbackProcesses` | {'int': 167} |
| `pssShmemKb` | {'int': 167} |
| `shmemKb` | {'int': 167} |
| `systemdProcesses` | {'int': 167} |
| `systemdPssKb` | {'int': 167} |
| `tmpfsDevShmKb` | {'int': 167} |
| `tmpfsOtherKb` | {'int': 167} |
| `tmpfsRunKb` | {'int': 167} |
| `tmpfsRunUserKb` | {'int': 167} |
| `tmpfsTailnetKb` | {'int': 167} |
| `tmpfsTotalUsedKb` | {'int': 167} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 167} |
| `boundedLogPssKb` | {'int': 167} |
| `boxNodeOtherPssKb` | {'int': 167} |
| `boxSystemPssKb` | {'int': 167} |
| `cookiePersistPssKb` | {'int': 167} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 167} |
| `desktopOtherPssKb` | {'int': 167} |
| `egressTunnelPssKb` | {'int': 167} |
| `execDaemonPrimaryPssKb` | {'int': 167} |
| `execDaemonWindowProcesses` | {'int': 167} |
| `execDaemonWindowPssKb` | {'int': 167} |
| `exitWatchPssKb` | {'int': 167} |
| `kind` | {'str': 167} |
| `memoryTuning` | {'bool': 167} |
| `memoryWatchPssKb` | {'int': 167} |
| `picomPssKb` | {'int': 167} |
| `playwrightServerPssKb` | {'int': 167} |
| `playwrightWorkerPssKb` | {'int': 167} |
| `sandHostPssKb` | {'int': 167} |
| `sessionSyncPssKb` | {'int': 167} |
| `storeFusePssKb` | {'int': 167} |
| `supervisorPssKb` | {'int': 167} |
| `systemdJournaldPssKb` | {'int': 167} |
| `systemdOtherPssKb` | {'int': 167} |
| `trustAnchorsPssKb` | {'int': 167} |
| `uaGovernorPssKb` | {'int': 167} |
| `unrecognizedNodeProcesses` | {'int': 167} |
| `unrecognizedNodePssKb` | {'int': 167} |
| `unrecognizedOtherPssKb` | {'int': 167} |
| `webBotAuthPssKb` | {'int': 167} |
| `websockifyPssKb` | {'int': 167} |
| `windowRouterPssKb` | {'int': 167} |
| `x11vncPssKb` | {'int': 167} |
| `xfcePanelPssKb` | {'int': 167} |
| `xfwm4PssKb` | {'int': 167} |
| `xvfbPssKb` | {'int': 167} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 33} |
| `kind` | {'str': 33} |
| `source` | {'str': 33} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=167 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
