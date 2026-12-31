# sandbox_telemetry_parse — 2026-12-31 03:58:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4092537 lines=5825
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2641 |
| `process_role_sample` | 2641 |
| `store_fuse_start` | 531 |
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
| `chromeBrowserPssKb` | {'int': 2641} |
| `chromeGpuPssKb` | {'int': 2641} |
| `chromeOtherPssKb` | {'int': 2641} |
| `chromeProcesses` | {'int': 2641} |
| `chromeProfiles` | {'int': 2641} |
| `chromeRendererMaxPssKb` | {'int': 2641} |
| `chromeRendererPssKb` | {'int': 2641} |
| `chromeRenderers` | {'int': 2641} |
| `chromeTabs` | {'int': 2641} |
| `chromeTabsProbedProfiles` | {'int': 2641} |
| `chromeUtilityPssKb` | {'int': 2641} |
| `desktopPssKb` | {'int': 2641} |
| `hostPssKb` | {'int': 2641} |
| `initMode` | {'str': 2641} |
| `kind` | {'str': 2641} |
| `memAvailableKb` | {'int': 2641} |
| `memTotalKb` | {'int': 2641} |
| `memoryTuning` | {'bool': 2641} |
| `otherPssKb` | {'int': 2641} |
| `processes` | {'int': 2641} |
| `pssFallbackProcesses` | {'int': 2641} |
| `pssShmemKb` | {'int': 2641} |
| `shmemKb` | {'int': 2641} |
| `systemdProcesses` | {'int': 2641} |
| `systemdPssKb` | {'int': 2641} |
| `tmpfsDevShmKb` | {'int': 2641} |
| `tmpfsOtherKb` | {'int': 2641} |
| `tmpfsRunKb` | {'int': 2641} |
| `tmpfsRunUserKb` | {'int': 2641} |
| `tmpfsTailnetKb` | {'int': 2641} |
| `tmpfsTotalUsedKb` | {'int': 2641} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2641} |
| `boundedLogPssKb` | {'int': 2641} |
| `boxNodeOtherPssKb` | {'int': 2641} |
| `boxSystemPssKb` | {'int': 2641} |
| `cookiePersistPssKb` | {'int': 2641} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2641} |
| `desktopOtherPssKb` | {'int': 2641} |
| `egressTunnelPssKb` | {'int': 2641} |
| `execDaemonPrimaryPssKb` | {'int': 2641} |
| `execDaemonWindowProcesses` | {'int': 2641} |
| `execDaemonWindowPssKb` | {'int': 2641} |
| `exitWatchPssKb` | {'int': 2641} |
| `kind` | {'str': 2641} |
| `memoryTuning` | {'bool': 2641} |
| `memoryWatchPssKb` | {'int': 2641} |
| `picomPssKb` | {'int': 2641} |
| `playwrightServerPssKb` | {'int': 2641} |
| `playwrightWorkerPssKb` | {'int': 2641} |
| `sandHostPssKb` | {'int': 2641} |
| `sessionSyncPssKb` | {'int': 2641} |
| `storeFusePssKb` | {'int': 2641} |
| `supervisorPssKb` | {'int': 2641} |
| `systemdJournaldPssKb` | {'int': 2641} |
| `systemdOtherPssKb` | {'int': 2641} |
| `trustAnchorsPssKb` | {'int': 2641} |
| `uaGovernorPssKb` | {'int': 2641} |
| `unrecognizedNodeProcesses` | {'int': 2641} |
| `unrecognizedNodePssKb` | {'int': 2641} |
| `unrecognizedOtherPssKb` | {'int': 2641} |
| `webBotAuthPssKb` | {'int': 2641} |
| `websockifyPssKb` | {'int': 2641} |
| `windowRouterPssKb` | {'int': 2641} |
| `x11vncPssKb` | {'int': 2641} |
| `xfcePanelPssKb` | {'int': 2641} |
| `xfwm4PssKb` | {'int': 2641} |
| `xvfbPssKb` | {'int': 2641} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 531} |
| `kind` | {'str': 531} |
| `source` | {'str': 531} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2641 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
