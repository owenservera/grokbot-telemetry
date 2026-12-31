# sandbox_telemetry_parse — 2026-12-31 07:07:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4304566 lines=6123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2778 |
| `process_role_sample` | 2778 |
| `store_fuse_start` | 555 |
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
| `chromeBrowserPssKb` | {'int': 2778} |
| `chromeGpuPssKb` | {'int': 2778} |
| `chromeOtherPssKb` | {'int': 2778} |
| `chromeProcesses` | {'int': 2778} |
| `chromeProfiles` | {'int': 2778} |
| `chromeRendererMaxPssKb` | {'int': 2778} |
| `chromeRendererPssKb` | {'int': 2778} |
| `chromeRenderers` | {'int': 2778} |
| `chromeTabs` | {'int': 2778} |
| `chromeTabsProbedProfiles` | {'int': 2778} |
| `chromeUtilityPssKb` | {'int': 2778} |
| `desktopPssKb` | {'int': 2778} |
| `hostPssKb` | {'int': 2778} |
| `initMode` | {'str': 2778} |
| `kind` | {'str': 2778} |
| `memAvailableKb` | {'int': 2778} |
| `memTotalKb` | {'int': 2778} |
| `memoryTuning` | {'bool': 2778} |
| `otherPssKb` | {'int': 2778} |
| `processes` | {'int': 2778} |
| `pssFallbackProcesses` | {'int': 2778} |
| `pssShmemKb` | {'int': 2778} |
| `shmemKb` | {'int': 2778} |
| `systemdProcesses` | {'int': 2778} |
| `systemdPssKb` | {'int': 2778} |
| `tmpfsDevShmKb` | {'int': 2778} |
| `tmpfsOtherKb` | {'int': 2778} |
| `tmpfsRunKb` | {'int': 2778} |
| `tmpfsRunUserKb` | {'int': 2778} |
| `tmpfsTailnetKb` | {'int': 2778} |
| `tmpfsTotalUsedKb` | {'int': 2778} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2778} |
| `boundedLogPssKb` | {'int': 2778} |
| `boxNodeOtherPssKb` | {'int': 2778} |
| `boxSystemPssKb` | {'int': 2778} |
| `cookiePersistPssKb` | {'int': 2778} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2778} |
| `desktopOtherPssKb` | {'int': 2778} |
| `egressTunnelPssKb` | {'int': 2778} |
| `execDaemonPrimaryPssKb` | {'int': 2778} |
| `execDaemonWindowProcesses` | {'int': 2778} |
| `execDaemonWindowPssKb` | {'int': 2778} |
| `exitWatchPssKb` | {'int': 2778} |
| `kind` | {'str': 2778} |
| `memoryTuning` | {'bool': 2778} |
| `memoryWatchPssKb` | {'int': 2778} |
| `picomPssKb` | {'int': 2778} |
| `playwrightServerPssKb` | {'int': 2778} |
| `playwrightWorkerPssKb` | {'int': 2778} |
| `sandHostPssKb` | {'int': 2778} |
| `sessionSyncPssKb` | {'int': 2778} |
| `storeFusePssKb` | {'int': 2778} |
| `supervisorPssKb` | {'int': 2778} |
| `systemdJournaldPssKb` | {'int': 2778} |
| `systemdOtherPssKb` | {'int': 2778} |
| `trustAnchorsPssKb` | {'int': 2778} |
| `uaGovernorPssKb` | {'int': 2778} |
| `unrecognizedNodeProcesses` | {'int': 2778} |
| `unrecognizedNodePssKb` | {'int': 2778} |
| `unrecognizedOtherPssKb` | {'int': 2778} |
| `webBotAuthPssKb` | {'int': 2778} |
| `websockifyPssKb` | {'int': 2778} |
| `windowRouterPssKb` | {'int': 2778} |
| `x11vncPssKb` | {'int': 2778} |
| `xfcePanelPssKb` | {'int': 2778} |
| `xfwm4PssKb` | {'int': 2778} |
| `xvfbPssKb` | {'int': 2778} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 555} |
| `kind` | {'str': 555} |
| `source` | {'str': 555} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2778 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
