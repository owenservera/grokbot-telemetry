# sandbox_telemetry_parse — 2026-12-31 18:06:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5009170 lines=7139
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3232 |
| `process_role_sample` | 3232 |
| `store_fuse_start` | 663 |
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
| `chromeBrowserPssKb` | {'int': 3232} |
| `chromeGpuPssKb` | {'int': 3232} |
| `chromeOtherPssKb` | {'int': 3232} |
| `chromeProcesses` | {'int': 3232} |
| `chromeProfiles` | {'int': 3232} |
| `chromeRendererMaxPssKb` | {'int': 3232} |
| `chromeRendererPssKb` | {'int': 3232} |
| `chromeRenderers` | {'int': 3232} |
| `chromeTabs` | {'int': 3232} |
| `chromeTabsProbedProfiles` | {'int': 3232} |
| `chromeUtilityPssKb` | {'int': 3232} |
| `desktopPssKb` | {'int': 3232} |
| `hostPssKb` | {'int': 3232} |
| `initMode` | {'str': 3232} |
| `kind` | {'str': 3232} |
| `memAvailableKb` | {'int': 3232} |
| `memTotalKb` | {'int': 3232} |
| `memoryTuning` | {'bool': 3232} |
| `otherPssKb` | {'int': 3232} |
| `processes` | {'int': 3232} |
| `pssFallbackProcesses` | {'int': 3232} |
| `pssShmemKb` | {'int': 3232} |
| `shmemKb` | {'int': 3232} |
| `systemdProcesses` | {'int': 3232} |
| `systemdPssKb` | {'int': 3232} |
| `tmpfsDevShmKb` | {'int': 3232} |
| `tmpfsOtherKb` | {'int': 3232} |
| `tmpfsRunKb` | {'int': 3232} |
| `tmpfsRunUserKb` | {'int': 3232} |
| `tmpfsTailnetKb` | {'int': 3232} |
| `tmpfsTotalUsedKb` | {'int': 3232} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3232} |
| `boundedLogPssKb` | {'int': 3232} |
| `boxNodeOtherPssKb` | {'int': 3232} |
| `boxSystemPssKb` | {'int': 3232} |
| `cookiePersistPssKb` | {'int': 3232} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3232} |
| `desktopOtherPssKb` | {'int': 3232} |
| `egressTunnelPssKb` | {'int': 3232} |
| `execDaemonPrimaryPssKb` | {'int': 3232} |
| `execDaemonWindowProcesses` | {'int': 3232} |
| `execDaemonWindowPssKb` | {'int': 3232} |
| `exitWatchPssKb` | {'int': 3232} |
| `kind` | {'str': 3232} |
| `memoryTuning` | {'bool': 3232} |
| `memoryWatchPssKb` | {'int': 3232} |
| `picomPssKb` | {'int': 3232} |
| `playwrightServerPssKb` | {'int': 3232} |
| `playwrightWorkerPssKb` | {'int': 3232} |
| `sandHostPssKb` | {'int': 3232} |
| `sessionSyncPssKb` | {'int': 3232} |
| `storeFusePssKb` | {'int': 3232} |
| `supervisorPssKb` | {'int': 3232} |
| `systemdJournaldPssKb` | {'int': 3232} |
| `systemdOtherPssKb` | {'int': 3232} |
| `trustAnchorsPssKb` | {'int': 3232} |
| `uaGovernorPssKb` | {'int': 3232} |
| `unrecognizedNodeProcesses` | {'int': 3232} |
| `unrecognizedNodePssKb` | {'int': 3232} |
| `unrecognizedOtherPssKb` | {'int': 3232} |
| `webBotAuthPssKb` | {'int': 3232} |
| `websockifyPssKb` | {'int': 3232} |
| `windowRouterPssKb` | {'int': 3232} |
| `x11vncPssKb` | {'int': 3232} |
| `xfcePanelPssKb` | {'int': 3232} |
| `xfwm4PssKb` | {'int': 3232} |
| `xvfbPssKb` | {'int': 3232} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 663} |
| `kind` | {'str': 663} |
| `source` | {'str': 663} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3232 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
