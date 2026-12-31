# sandbox_telemetry_parse — 2026-12-31 07:58:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4348184 lines=6188
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2806 |
| `process_role_sample` | 2806 |
| `store_fuse_start` | 564 |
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
| `chromeBrowserPssKb` | {'int': 2806} |
| `chromeGpuPssKb` | {'int': 2806} |
| `chromeOtherPssKb` | {'int': 2806} |
| `chromeProcesses` | {'int': 2806} |
| `chromeProfiles` | {'int': 2806} |
| `chromeRendererMaxPssKb` | {'int': 2806} |
| `chromeRendererPssKb` | {'int': 2806} |
| `chromeRenderers` | {'int': 2806} |
| `chromeTabs` | {'int': 2806} |
| `chromeTabsProbedProfiles` | {'int': 2806} |
| `chromeUtilityPssKb` | {'int': 2806} |
| `desktopPssKb` | {'int': 2806} |
| `hostPssKb` | {'int': 2806} |
| `initMode` | {'str': 2806} |
| `kind` | {'str': 2806} |
| `memAvailableKb` | {'int': 2806} |
| `memTotalKb` | {'int': 2806} |
| `memoryTuning` | {'bool': 2806} |
| `otherPssKb` | {'int': 2806} |
| `processes` | {'int': 2806} |
| `pssFallbackProcesses` | {'int': 2806} |
| `pssShmemKb` | {'int': 2806} |
| `shmemKb` | {'int': 2806} |
| `systemdProcesses` | {'int': 2806} |
| `systemdPssKb` | {'int': 2806} |
| `tmpfsDevShmKb` | {'int': 2806} |
| `tmpfsOtherKb` | {'int': 2806} |
| `tmpfsRunKb` | {'int': 2806} |
| `tmpfsRunUserKb` | {'int': 2806} |
| `tmpfsTailnetKb` | {'int': 2806} |
| `tmpfsTotalUsedKb` | {'int': 2806} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2806} |
| `boundedLogPssKb` | {'int': 2806} |
| `boxNodeOtherPssKb` | {'int': 2806} |
| `boxSystemPssKb` | {'int': 2806} |
| `cookiePersistPssKb` | {'int': 2806} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2806} |
| `desktopOtherPssKb` | {'int': 2806} |
| `egressTunnelPssKb` | {'int': 2806} |
| `execDaemonPrimaryPssKb` | {'int': 2806} |
| `execDaemonWindowProcesses` | {'int': 2806} |
| `execDaemonWindowPssKb` | {'int': 2806} |
| `exitWatchPssKb` | {'int': 2806} |
| `kind` | {'str': 2806} |
| `memoryTuning` | {'bool': 2806} |
| `memoryWatchPssKb` | {'int': 2806} |
| `picomPssKb` | {'int': 2806} |
| `playwrightServerPssKb` | {'int': 2806} |
| `playwrightWorkerPssKb` | {'int': 2806} |
| `sandHostPssKb` | {'int': 2806} |
| `sessionSyncPssKb` | {'int': 2806} |
| `storeFusePssKb` | {'int': 2806} |
| `supervisorPssKb` | {'int': 2806} |
| `systemdJournaldPssKb` | {'int': 2806} |
| `systemdOtherPssKb` | {'int': 2806} |
| `trustAnchorsPssKb` | {'int': 2806} |
| `uaGovernorPssKb` | {'int': 2806} |
| `unrecognizedNodeProcesses` | {'int': 2806} |
| `unrecognizedNodePssKb` | {'int': 2806} |
| `unrecognizedOtherPssKb` | {'int': 2806} |
| `webBotAuthPssKb` | {'int': 2806} |
| `websockifyPssKb` | {'int': 2806} |
| `windowRouterPssKb` | {'int': 2806} |
| `x11vncPssKb` | {'int': 2806} |
| `xfcePanelPssKb` | {'int': 2806} |
| `xfwm4PssKb` | {'int': 2806} |
| `xvfbPssKb` | {'int': 2806} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 564} |
| `kind` | {'str': 564} |
| `source` | {'str': 564} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2806 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
