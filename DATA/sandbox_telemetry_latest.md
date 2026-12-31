# sandbox_telemetry_parse — 2026-12-31 15:01:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4815038 lines=6857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3107 |
| `process_role_sample` | 3107 |
| `store_fuse_start` | 631 |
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
| `chromeBrowserPssKb` | {'int': 3107} |
| `chromeGpuPssKb` | {'int': 3107} |
| `chromeOtherPssKb` | {'int': 3107} |
| `chromeProcesses` | {'int': 3107} |
| `chromeProfiles` | {'int': 3107} |
| `chromeRendererMaxPssKb` | {'int': 3107} |
| `chromeRendererPssKb` | {'int': 3107} |
| `chromeRenderers` | {'int': 3107} |
| `chromeTabs` | {'int': 3107} |
| `chromeTabsProbedProfiles` | {'int': 3107} |
| `chromeUtilityPssKb` | {'int': 3107} |
| `desktopPssKb` | {'int': 3107} |
| `hostPssKb` | {'int': 3107} |
| `initMode` | {'str': 3107} |
| `kind` | {'str': 3107} |
| `memAvailableKb` | {'int': 3107} |
| `memTotalKb` | {'int': 3107} |
| `memoryTuning` | {'bool': 3107} |
| `otherPssKb` | {'int': 3107} |
| `processes` | {'int': 3107} |
| `pssFallbackProcesses` | {'int': 3107} |
| `pssShmemKb` | {'int': 3107} |
| `shmemKb` | {'int': 3107} |
| `systemdProcesses` | {'int': 3107} |
| `systemdPssKb` | {'int': 3107} |
| `tmpfsDevShmKb` | {'int': 3107} |
| `tmpfsOtherKb` | {'int': 3107} |
| `tmpfsRunKb` | {'int': 3107} |
| `tmpfsRunUserKb` | {'int': 3107} |
| `tmpfsTailnetKb` | {'int': 3107} |
| `tmpfsTotalUsedKb` | {'int': 3107} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3107} |
| `boundedLogPssKb` | {'int': 3107} |
| `boxNodeOtherPssKb` | {'int': 3107} |
| `boxSystemPssKb` | {'int': 3107} |
| `cookiePersistPssKb` | {'int': 3107} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3107} |
| `desktopOtherPssKb` | {'int': 3107} |
| `egressTunnelPssKb` | {'int': 3107} |
| `execDaemonPrimaryPssKb` | {'int': 3107} |
| `execDaemonWindowProcesses` | {'int': 3107} |
| `execDaemonWindowPssKb` | {'int': 3107} |
| `exitWatchPssKb` | {'int': 3107} |
| `kind` | {'str': 3107} |
| `memoryTuning` | {'bool': 3107} |
| `memoryWatchPssKb` | {'int': 3107} |
| `picomPssKb` | {'int': 3107} |
| `playwrightServerPssKb` | {'int': 3107} |
| `playwrightWorkerPssKb` | {'int': 3107} |
| `sandHostPssKb` | {'int': 3107} |
| `sessionSyncPssKb` | {'int': 3107} |
| `storeFusePssKb` | {'int': 3107} |
| `supervisorPssKb` | {'int': 3107} |
| `systemdJournaldPssKb` | {'int': 3107} |
| `systemdOtherPssKb` | {'int': 3107} |
| `trustAnchorsPssKb` | {'int': 3107} |
| `uaGovernorPssKb` | {'int': 3107} |
| `unrecognizedNodeProcesses` | {'int': 3107} |
| `unrecognizedNodePssKb` | {'int': 3107} |
| `unrecognizedOtherPssKb` | {'int': 3107} |
| `webBotAuthPssKb` | {'int': 3107} |
| `websockifyPssKb` | {'int': 3107} |
| `windowRouterPssKb` | {'int': 3107} |
| `x11vncPssKb` | {'int': 3107} |
| `xfcePanelPssKb` | {'int': 3107} |
| `xfwm4PssKb` | {'int': 3107} |
| `xvfbPssKb` | {'int': 3107} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 631} |
| `kind` | {'str': 631} |
| `source` | {'str': 631} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3107 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
