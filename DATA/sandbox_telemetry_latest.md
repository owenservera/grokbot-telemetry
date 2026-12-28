# sandbox_telemetry_parse — 2026-12-28 20:01:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=381982 lines=553
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 246 |
| `process_role_sample` | 246 |
| `store_fuse_start` | 53 |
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
| `chromeBrowserPssKb` | {'int': 246} |
| `chromeGpuPssKb` | {'int': 246} |
| `chromeOtherPssKb` | {'int': 246} |
| `chromeProcesses` | {'int': 246} |
| `chromeProfiles` | {'int': 246} |
| `chromeRendererMaxPssKb` | {'int': 246} |
| `chromeRendererPssKb` | {'int': 246} |
| `chromeRenderers` | {'int': 246} |
| `chromeTabs` | {'int': 246} |
| `chromeTabsProbedProfiles` | {'int': 246} |
| `chromeUtilityPssKb` | {'int': 246} |
| `desktopPssKb` | {'int': 246} |
| `hostPssKb` | {'int': 246} |
| `initMode` | {'str': 246} |
| `kind` | {'str': 246} |
| `memAvailableKb` | {'int': 246} |
| `memTotalKb` | {'int': 246} |
| `memoryTuning` | {'bool': 246} |
| `otherPssKb` | {'int': 246} |
| `processes` | {'int': 246} |
| `pssFallbackProcesses` | {'int': 246} |
| `pssShmemKb` | {'int': 246} |
| `shmemKb` | {'int': 246} |
| `systemdProcesses` | {'int': 246} |
| `systemdPssKb` | {'int': 246} |
| `tmpfsDevShmKb` | {'int': 246} |
| `tmpfsOtherKb` | {'int': 246} |
| `tmpfsRunKb` | {'int': 246} |
| `tmpfsRunUserKb` | {'int': 246} |
| `tmpfsTailnetKb` | {'int': 246} |
| `tmpfsTotalUsedKb` | {'int': 246} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 246} |
| `boundedLogPssKb` | {'int': 246} |
| `boxNodeOtherPssKb` | {'int': 246} |
| `boxSystemPssKb` | {'int': 246} |
| `cookiePersistPssKb` | {'int': 246} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 246} |
| `desktopOtherPssKb` | {'int': 246} |
| `egressTunnelPssKb` | {'int': 246} |
| `execDaemonPrimaryPssKb` | {'int': 246} |
| `execDaemonWindowProcesses` | {'int': 246} |
| `execDaemonWindowPssKb` | {'int': 246} |
| `exitWatchPssKb` | {'int': 246} |
| `kind` | {'str': 246} |
| `memoryTuning` | {'bool': 246} |
| `memoryWatchPssKb` | {'int': 246} |
| `picomPssKb` | {'int': 246} |
| `playwrightServerPssKb` | {'int': 246} |
| `playwrightWorkerPssKb` | {'int': 246} |
| `sandHostPssKb` | {'int': 246} |
| `sessionSyncPssKb` | {'int': 246} |
| `storeFusePssKb` | {'int': 246} |
| `supervisorPssKb` | {'int': 246} |
| `systemdJournaldPssKb` | {'int': 246} |
| `systemdOtherPssKb` | {'int': 246} |
| `trustAnchorsPssKb` | {'int': 246} |
| `uaGovernorPssKb` | {'int': 246} |
| `unrecognizedNodeProcesses` | {'int': 246} |
| `unrecognizedNodePssKb` | {'int': 246} |
| `unrecognizedOtherPssKb` | {'int': 246} |
| `webBotAuthPssKb` | {'int': 246} |
| `websockifyPssKb` | {'int': 246} |
| `windowRouterPssKb` | {'int': 246} |
| `x11vncPssKb` | {'int': 246} |
| `xfcePanelPssKb` | {'int': 246} |
| `xfwm4PssKb` | {'int': 246} |
| `xvfbPssKb` | {'int': 246} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 53} |
| `kind` | {'str': 53} |
| `source` | {'str': 53} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=246 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
