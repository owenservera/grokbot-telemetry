# sandbox_telemetry_parse — 2026-12-31 13:53:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4741977 lines=6750
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3060 |
| `process_role_sample` | 3060 |
| `store_fuse_start` | 618 |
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
| `chromeBrowserPssKb` | {'int': 3060} |
| `chromeGpuPssKb` | {'int': 3060} |
| `chromeOtherPssKb` | {'int': 3060} |
| `chromeProcesses` | {'int': 3060} |
| `chromeProfiles` | {'int': 3060} |
| `chromeRendererMaxPssKb` | {'int': 3060} |
| `chromeRendererPssKb` | {'int': 3060} |
| `chromeRenderers` | {'int': 3060} |
| `chromeTabs` | {'int': 3060} |
| `chromeTabsProbedProfiles` | {'int': 3060} |
| `chromeUtilityPssKb` | {'int': 3060} |
| `desktopPssKb` | {'int': 3060} |
| `hostPssKb` | {'int': 3060} |
| `initMode` | {'str': 3060} |
| `kind` | {'str': 3060} |
| `memAvailableKb` | {'int': 3060} |
| `memTotalKb` | {'int': 3060} |
| `memoryTuning` | {'bool': 3060} |
| `otherPssKb` | {'int': 3060} |
| `processes` | {'int': 3060} |
| `pssFallbackProcesses` | {'int': 3060} |
| `pssShmemKb` | {'int': 3060} |
| `shmemKb` | {'int': 3060} |
| `systemdProcesses` | {'int': 3060} |
| `systemdPssKb` | {'int': 3060} |
| `tmpfsDevShmKb` | {'int': 3060} |
| `tmpfsOtherKb` | {'int': 3060} |
| `tmpfsRunKb` | {'int': 3060} |
| `tmpfsRunUserKb` | {'int': 3060} |
| `tmpfsTailnetKb` | {'int': 3060} |
| `tmpfsTotalUsedKb` | {'int': 3060} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3060} |
| `boundedLogPssKb` | {'int': 3060} |
| `boxNodeOtherPssKb` | {'int': 3060} |
| `boxSystemPssKb` | {'int': 3060} |
| `cookiePersistPssKb` | {'int': 3060} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3060} |
| `desktopOtherPssKb` | {'int': 3060} |
| `egressTunnelPssKb` | {'int': 3060} |
| `execDaemonPrimaryPssKb` | {'int': 3060} |
| `execDaemonWindowProcesses` | {'int': 3060} |
| `execDaemonWindowPssKb` | {'int': 3060} |
| `exitWatchPssKb` | {'int': 3060} |
| `kind` | {'str': 3060} |
| `memoryTuning` | {'bool': 3060} |
| `memoryWatchPssKb` | {'int': 3060} |
| `picomPssKb` | {'int': 3060} |
| `playwrightServerPssKb` | {'int': 3060} |
| `playwrightWorkerPssKb` | {'int': 3060} |
| `sandHostPssKb` | {'int': 3060} |
| `sessionSyncPssKb` | {'int': 3060} |
| `storeFusePssKb` | {'int': 3060} |
| `supervisorPssKb` | {'int': 3060} |
| `systemdJournaldPssKb` | {'int': 3060} |
| `systemdOtherPssKb` | {'int': 3060} |
| `trustAnchorsPssKb` | {'int': 3060} |
| `uaGovernorPssKb` | {'int': 3060} |
| `unrecognizedNodeProcesses` | {'int': 3060} |
| `unrecognizedNodePssKb` | {'int': 3060} |
| `unrecognizedOtherPssKb` | {'int': 3060} |
| `webBotAuthPssKb` | {'int': 3060} |
| `websockifyPssKb` | {'int': 3060} |
| `windowRouterPssKb` | {'int': 3060} |
| `x11vncPssKb` | {'int': 3060} |
| `xfcePanelPssKb` | {'int': 3060} |
| `xfwm4PssKb` | {'int': 3060} |
| `xvfbPssKb` | {'int': 3060} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 618} |
| `kind` | {'str': 618} |
| `source` | {'str': 618} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3060 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
