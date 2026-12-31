# sandbox_telemetry_parse — 2026-12-31 09:09:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4422679 lines=6295
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2854 |
| `process_role_sample` | 2854 |
| `store_fuse_start` | 575 |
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
| `chromeBrowserPssKb` | {'int': 2854} |
| `chromeGpuPssKb` | {'int': 2854} |
| `chromeOtherPssKb` | {'int': 2854} |
| `chromeProcesses` | {'int': 2854} |
| `chromeProfiles` | {'int': 2854} |
| `chromeRendererMaxPssKb` | {'int': 2854} |
| `chromeRendererPssKb` | {'int': 2854} |
| `chromeRenderers` | {'int': 2854} |
| `chromeTabs` | {'int': 2854} |
| `chromeTabsProbedProfiles` | {'int': 2854} |
| `chromeUtilityPssKb` | {'int': 2854} |
| `desktopPssKb` | {'int': 2854} |
| `hostPssKb` | {'int': 2854} |
| `initMode` | {'str': 2854} |
| `kind` | {'str': 2854} |
| `memAvailableKb` | {'int': 2854} |
| `memTotalKb` | {'int': 2854} |
| `memoryTuning` | {'bool': 2854} |
| `otherPssKb` | {'int': 2854} |
| `processes` | {'int': 2854} |
| `pssFallbackProcesses` | {'int': 2854} |
| `pssShmemKb` | {'int': 2854} |
| `shmemKb` | {'int': 2854} |
| `systemdProcesses` | {'int': 2854} |
| `systemdPssKb` | {'int': 2854} |
| `tmpfsDevShmKb` | {'int': 2854} |
| `tmpfsOtherKb` | {'int': 2854} |
| `tmpfsRunKb` | {'int': 2854} |
| `tmpfsRunUserKb` | {'int': 2854} |
| `tmpfsTailnetKb` | {'int': 2854} |
| `tmpfsTotalUsedKb` | {'int': 2854} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2854} |
| `boundedLogPssKb` | {'int': 2854} |
| `boxNodeOtherPssKb` | {'int': 2854} |
| `boxSystemPssKb` | {'int': 2854} |
| `cookiePersistPssKb` | {'int': 2854} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2854} |
| `desktopOtherPssKb` | {'int': 2854} |
| `egressTunnelPssKb` | {'int': 2854} |
| `execDaemonPrimaryPssKb` | {'int': 2854} |
| `execDaemonWindowProcesses` | {'int': 2854} |
| `execDaemonWindowPssKb` | {'int': 2854} |
| `exitWatchPssKb` | {'int': 2854} |
| `kind` | {'str': 2854} |
| `memoryTuning` | {'bool': 2854} |
| `memoryWatchPssKb` | {'int': 2854} |
| `picomPssKb` | {'int': 2854} |
| `playwrightServerPssKb` | {'int': 2854} |
| `playwrightWorkerPssKb` | {'int': 2854} |
| `sandHostPssKb` | {'int': 2854} |
| `sessionSyncPssKb` | {'int': 2854} |
| `storeFusePssKb` | {'int': 2854} |
| `supervisorPssKb` | {'int': 2854} |
| `systemdJournaldPssKb` | {'int': 2854} |
| `systemdOtherPssKb` | {'int': 2854} |
| `trustAnchorsPssKb` | {'int': 2854} |
| `uaGovernorPssKb` | {'int': 2854} |
| `unrecognizedNodeProcesses` | {'int': 2854} |
| `unrecognizedNodePssKb` | {'int': 2854} |
| `unrecognizedOtherPssKb` | {'int': 2854} |
| `webBotAuthPssKb` | {'int': 2854} |
| `websockifyPssKb` | {'int': 2854} |
| `windowRouterPssKb` | {'int': 2854} |
| `x11vncPssKb` | {'int': 2854} |
| `xfcePanelPssKb` | {'int': 2854} |
| `xfwm4PssKb` | {'int': 2854} |
| `xvfbPssKb` | {'int': 2854} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 575} |
| `kind` | {'str': 575} |
| `source` | {'str': 575} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2854 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
