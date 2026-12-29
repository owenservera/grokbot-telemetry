# sandbox_telemetry_parse — 2026-12-29 22:44:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2172214 lines=3088
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1402 |
| `process_role_sample` | 1402 |
| `store_fuse_start` | 276 |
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
| `chromeBrowserPssKb` | {'int': 1402} |
| `chromeGpuPssKb` | {'int': 1402} |
| `chromeOtherPssKb` | {'int': 1402} |
| `chromeProcesses` | {'int': 1402} |
| `chromeProfiles` | {'int': 1402} |
| `chromeRendererMaxPssKb` | {'int': 1402} |
| `chromeRendererPssKb` | {'int': 1402} |
| `chromeRenderers` | {'int': 1402} |
| `chromeTabs` | {'int': 1402} |
| `chromeTabsProbedProfiles` | {'int': 1402} |
| `chromeUtilityPssKb` | {'int': 1402} |
| `desktopPssKb` | {'int': 1402} |
| `hostPssKb` | {'int': 1402} |
| `initMode` | {'str': 1402} |
| `kind` | {'str': 1402} |
| `memAvailableKb` | {'int': 1402} |
| `memTotalKb` | {'int': 1402} |
| `memoryTuning` | {'bool': 1402} |
| `otherPssKb` | {'int': 1402} |
| `processes` | {'int': 1402} |
| `pssFallbackProcesses` | {'int': 1402} |
| `pssShmemKb` | {'int': 1402} |
| `shmemKb` | {'int': 1402} |
| `systemdProcesses` | {'int': 1402} |
| `systemdPssKb` | {'int': 1402} |
| `tmpfsDevShmKb` | {'int': 1402} |
| `tmpfsOtherKb` | {'int': 1402} |
| `tmpfsRunKb` | {'int': 1402} |
| `tmpfsRunUserKb` | {'int': 1402} |
| `tmpfsTailnetKb` | {'int': 1402} |
| `tmpfsTotalUsedKb` | {'int': 1402} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1402} |
| `boundedLogPssKb` | {'int': 1402} |
| `boxNodeOtherPssKb` | {'int': 1402} |
| `boxSystemPssKb` | {'int': 1402} |
| `cookiePersistPssKb` | {'int': 1402} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1402} |
| `desktopOtherPssKb` | {'int': 1402} |
| `egressTunnelPssKb` | {'int': 1402} |
| `execDaemonPrimaryPssKb` | {'int': 1402} |
| `execDaemonWindowProcesses` | {'int': 1402} |
| `execDaemonWindowPssKb` | {'int': 1402} |
| `exitWatchPssKb` | {'int': 1402} |
| `kind` | {'str': 1402} |
| `memoryTuning` | {'bool': 1402} |
| `memoryWatchPssKb` | {'int': 1402} |
| `picomPssKb` | {'int': 1402} |
| `playwrightServerPssKb` | {'int': 1402} |
| `playwrightWorkerPssKb` | {'int': 1402} |
| `sandHostPssKb` | {'int': 1402} |
| `sessionSyncPssKb` | {'int': 1402} |
| `storeFusePssKb` | {'int': 1402} |
| `supervisorPssKb` | {'int': 1402} |
| `systemdJournaldPssKb` | {'int': 1402} |
| `systemdOtherPssKb` | {'int': 1402} |
| `trustAnchorsPssKb` | {'int': 1402} |
| `uaGovernorPssKb` | {'int': 1402} |
| `unrecognizedNodeProcesses` | {'int': 1402} |
| `unrecognizedNodePssKb` | {'int': 1402} |
| `unrecognizedOtherPssKb` | {'int': 1402} |
| `webBotAuthPssKb` | {'int': 1402} |
| `websockifyPssKb` | {'int': 1402} |
| `windowRouterPssKb` | {'int': 1402} |
| `x11vncPssKb` | {'int': 1402} |
| `xfcePanelPssKb` | {'int': 1402} |
| `xfwm4PssKb` | {'int': 1402} |
| `xvfbPssKb` | {'int': 1402} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 276} |
| `kind` | {'str': 276} |
| `source` | {'str': 276} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1402 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
