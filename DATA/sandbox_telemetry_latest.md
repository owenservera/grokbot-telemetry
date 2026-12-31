# sandbox_telemetry_parse — 2026-12-31 03:36:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4073843 lines=5797
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2629 |
| `process_role_sample` | 2629 |
| `store_fuse_start` | 527 |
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
| `chromeBrowserPssKb` | {'int': 2629} |
| `chromeGpuPssKb` | {'int': 2629} |
| `chromeOtherPssKb` | {'int': 2629} |
| `chromeProcesses` | {'int': 2629} |
| `chromeProfiles` | {'int': 2629} |
| `chromeRendererMaxPssKb` | {'int': 2629} |
| `chromeRendererPssKb` | {'int': 2629} |
| `chromeRenderers` | {'int': 2629} |
| `chromeTabs` | {'int': 2629} |
| `chromeTabsProbedProfiles` | {'int': 2629} |
| `chromeUtilityPssKb` | {'int': 2629} |
| `desktopPssKb` | {'int': 2629} |
| `hostPssKb` | {'int': 2629} |
| `initMode` | {'str': 2629} |
| `kind` | {'str': 2629} |
| `memAvailableKb` | {'int': 2629} |
| `memTotalKb` | {'int': 2629} |
| `memoryTuning` | {'bool': 2629} |
| `otherPssKb` | {'int': 2629} |
| `processes` | {'int': 2629} |
| `pssFallbackProcesses` | {'int': 2629} |
| `pssShmemKb` | {'int': 2629} |
| `shmemKb` | {'int': 2629} |
| `systemdProcesses` | {'int': 2629} |
| `systemdPssKb` | {'int': 2629} |
| `tmpfsDevShmKb` | {'int': 2629} |
| `tmpfsOtherKb` | {'int': 2629} |
| `tmpfsRunKb` | {'int': 2629} |
| `tmpfsRunUserKb` | {'int': 2629} |
| `tmpfsTailnetKb` | {'int': 2629} |
| `tmpfsTotalUsedKb` | {'int': 2629} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2629} |
| `boundedLogPssKb` | {'int': 2629} |
| `boxNodeOtherPssKb` | {'int': 2629} |
| `boxSystemPssKb` | {'int': 2629} |
| `cookiePersistPssKb` | {'int': 2629} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2629} |
| `desktopOtherPssKb` | {'int': 2629} |
| `egressTunnelPssKb` | {'int': 2629} |
| `execDaemonPrimaryPssKb` | {'int': 2629} |
| `execDaemonWindowProcesses` | {'int': 2629} |
| `execDaemonWindowPssKb` | {'int': 2629} |
| `exitWatchPssKb` | {'int': 2629} |
| `kind` | {'str': 2629} |
| `memoryTuning` | {'bool': 2629} |
| `memoryWatchPssKb` | {'int': 2629} |
| `picomPssKb` | {'int': 2629} |
| `playwrightServerPssKb` | {'int': 2629} |
| `playwrightWorkerPssKb` | {'int': 2629} |
| `sandHostPssKb` | {'int': 2629} |
| `sessionSyncPssKb` | {'int': 2629} |
| `storeFusePssKb` | {'int': 2629} |
| `supervisorPssKb` | {'int': 2629} |
| `systemdJournaldPssKb` | {'int': 2629} |
| `systemdOtherPssKb` | {'int': 2629} |
| `trustAnchorsPssKb` | {'int': 2629} |
| `uaGovernorPssKb` | {'int': 2629} |
| `unrecognizedNodeProcesses` | {'int': 2629} |
| `unrecognizedNodePssKb` | {'int': 2629} |
| `unrecognizedOtherPssKb` | {'int': 2629} |
| `webBotAuthPssKb` | {'int': 2629} |
| `websockifyPssKb` | {'int': 2629} |
| `windowRouterPssKb` | {'int': 2629} |
| `x11vncPssKb` | {'int': 2629} |
| `xfcePanelPssKb` | {'int': 2629} |
| `xfwm4PssKb` | {'int': 2629} |
| `xvfbPssKb` | {'int': 2629} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 527} |
| `kind` | {'str': 527} |
| `source` | {'str': 527} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2629 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
