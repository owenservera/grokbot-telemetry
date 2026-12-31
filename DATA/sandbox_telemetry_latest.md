# sandbox_telemetry_parse — 2026-12-31 03:31:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4067632 lines=5788
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2625 |
| `process_role_sample` | 2625 |
| `store_fuse_start` | 526 |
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
| `chromeBrowserPssKb` | {'int': 2625} |
| `chromeGpuPssKb` | {'int': 2625} |
| `chromeOtherPssKb` | {'int': 2625} |
| `chromeProcesses` | {'int': 2625} |
| `chromeProfiles` | {'int': 2625} |
| `chromeRendererMaxPssKb` | {'int': 2625} |
| `chromeRendererPssKb` | {'int': 2625} |
| `chromeRenderers` | {'int': 2625} |
| `chromeTabs` | {'int': 2625} |
| `chromeTabsProbedProfiles` | {'int': 2625} |
| `chromeUtilityPssKb` | {'int': 2625} |
| `desktopPssKb` | {'int': 2625} |
| `hostPssKb` | {'int': 2625} |
| `initMode` | {'str': 2625} |
| `kind` | {'str': 2625} |
| `memAvailableKb` | {'int': 2625} |
| `memTotalKb` | {'int': 2625} |
| `memoryTuning` | {'bool': 2625} |
| `otherPssKb` | {'int': 2625} |
| `processes` | {'int': 2625} |
| `pssFallbackProcesses` | {'int': 2625} |
| `pssShmemKb` | {'int': 2625} |
| `shmemKb` | {'int': 2625} |
| `systemdProcesses` | {'int': 2625} |
| `systemdPssKb` | {'int': 2625} |
| `tmpfsDevShmKb` | {'int': 2625} |
| `tmpfsOtherKb` | {'int': 2625} |
| `tmpfsRunKb` | {'int': 2625} |
| `tmpfsRunUserKb` | {'int': 2625} |
| `tmpfsTailnetKb` | {'int': 2625} |
| `tmpfsTotalUsedKb` | {'int': 2625} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2625} |
| `boundedLogPssKb` | {'int': 2625} |
| `boxNodeOtherPssKb` | {'int': 2625} |
| `boxSystemPssKb` | {'int': 2625} |
| `cookiePersistPssKb` | {'int': 2625} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2625} |
| `desktopOtherPssKb` | {'int': 2625} |
| `egressTunnelPssKb` | {'int': 2625} |
| `execDaemonPrimaryPssKb` | {'int': 2625} |
| `execDaemonWindowProcesses` | {'int': 2625} |
| `execDaemonWindowPssKb` | {'int': 2625} |
| `exitWatchPssKb` | {'int': 2625} |
| `kind` | {'str': 2625} |
| `memoryTuning` | {'bool': 2625} |
| `memoryWatchPssKb` | {'int': 2625} |
| `picomPssKb` | {'int': 2625} |
| `playwrightServerPssKb` | {'int': 2625} |
| `playwrightWorkerPssKb` | {'int': 2625} |
| `sandHostPssKb` | {'int': 2625} |
| `sessionSyncPssKb` | {'int': 2625} |
| `storeFusePssKb` | {'int': 2625} |
| `supervisorPssKb` | {'int': 2625} |
| `systemdJournaldPssKb` | {'int': 2625} |
| `systemdOtherPssKb` | {'int': 2625} |
| `trustAnchorsPssKb` | {'int': 2625} |
| `uaGovernorPssKb` | {'int': 2625} |
| `unrecognizedNodeProcesses` | {'int': 2625} |
| `unrecognizedNodePssKb` | {'int': 2625} |
| `unrecognizedOtherPssKb` | {'int': 2625} |
| `webBotAuthPssKb` | {'int': 2625} |
| `websockifyPssKb` | {'int': 2625} |
| `windowRouterPssKb` | {'int': 2625} |
| `x11vncPssKb` | {'int': 2625} |
| `xfcePanelPssKb` | {'int': 2625} |
| `xfwm4PssKb` | {'int': 2625} |
| `xvfbPssKb` | {'int': 2625} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 526} |
| `kind` | {'str': 526} |
| `source` | {'str': 526} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2625 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
