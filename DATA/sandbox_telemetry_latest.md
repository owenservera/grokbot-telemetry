# sandbox_telemetry_parse — 2026-12-30 15:24:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3281125 lines=4658
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2118 |
| `process_role_sample` | 2118 |
| `store_fuse_start` | 414 |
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
| `chromeBrowserPssKb` | {'int': 2118} |
| `chromeGpuPssKb` | {'int': 2118} |
| `chromeOtherPssKb` | {'int': 2118} |
| `chromeProcesses` | {'int': 2118} |
| `chromeProfiles` | {'int': 2118} |
| `chromeRendererMaxPssKb` | {'int': 2118} |
| `chromeRendererPssKb` | {'int': 2118} |
| `chromeRenderers` | {'int': 2118} |
| `chromeTabs` | {'int': 2118} |
| `chromeTabsProbedProfiles` | {'int': 2118} |
| `chromeUtilityPssKb` | {'int': 2118} |
| `desktopPssKb` | {'int': 2118} |
| `hostPssKb` | {'int': 2118} |
| `initMode` | {'str': 2118} |
| `kind` | {'str': 2118} |
| `memAvailableKb` | {'int': 2118} |
| `memTotalKb` | {'int': 2118} |
| `memoryTuning` | {'bool': 2118} |
| `otherPssKb` | {'int': 2118} |
| `processes` | {'int': 2118} |
| `pssFallbackProcesses` | {'int': 2118} |
| `pssShmemKb` | {'int': 2118} |
| `shmemKb` | {'int': 2118} |
| `systemdProcesses` | {'int': 2118} |
| `systemdPssKb` | {'int': 2118} |
| `tmpfsDevShmKb` | {'int': 2118} |
| `tmpfsOtherKb` | {'int': 2118} |
| `tmpfsRunKb` | {'int': 2118} |
| `tmpfsRunUserKb` | {'int': 2118} |
| `tmpfsTailnetKb` | {'int': 2118} |
| `tmpfsTotalUsedKb` | {'int': 2118} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2118} |
| `boundedLogPssKb` | {'int': 2118} |
| `boxNodeOtherPssKb` | {'int': 2118} |
| `boxSystemPssKb` | {'int': 2118} |
| `cookiePersistPssKb` | {'int': 2118} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2118} |
| `desktopOtherPssKb` | {'int': 2118} |
| `egressTunnelPssKb` | {'int': 2118} |
| `execDaemonPrimaryPssKb` | {'int': 2118} |
| `execDaemonWindowProcesses` | {'int': 2118} |
| `execDaemonWindowPssKb` | {'int': 2118} |
| `exitWatchPssKb` | {'int': 2118} |
| `kind` | {'str': 2118} |
| `memoryTuning` | {'bool': 2118} |
| `memoryWatchPssKb` | {'int': 2118} |
| `picomPssKb` | {'int': 2118} |
| `playwrightServerPssKb` | {'int': 2118} |
| `playwrightWorkerPssKb` | {'int': 2118} |
| `sandHostPssKb` | {'int': 2118} |
| `sessionSyncPssKb` | {'int': 2118} |
| `storeFusePssKb` | {'int': 2118} |
| `supervisorPssKb` | {'int': 2118} |
| `systemdJournaldPssKb` | {'int': 2118} |
| `systemdOtherPssKb` | {'int': 2118} |
| `trustAnchorsPssKb` | {'int': 2118} |
| `uaGovernorPssKb` | {'int': 2118} |
| `unrecognizedNodeProcesses` | {'int': 2118} |
| `unrecognizedNodePssKb` | {'int': 2118} |
| `unrecognizedOtherPssKb` | {'int': 2118} |
| `webBotAuthPssKb` | {'int': 2118} |
| `websockifyPssKb` | {'int': 2118} |
| `windowRouterPssKb` | {'int': 2118} |
| `x11vncPssKb` | {'int': 2118} |
| `xfcePanelPssKb` | {'int': 2118} |
| `xfwm4PssKb` | {'int': 2118} |
| `xvfbPssKb` | {'int': 2118} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2118 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
