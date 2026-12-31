# sandbox_telemetry_parse — 2026-12-31 11:07:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4561961 lines=6491
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2944 |
| `process_role_sample` | 2944 |
| `store_fuse_start` | 591 |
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
| `chromeBrowserPssKb` | {'int': 2944} |
| `chromeGpuPssKb` | {'int': 2944} |
| `chromeOtherPssKb` | {'int': 2944} |
| `chromeProcesses` | {'int': 2944} |
| `chromeProfiles` | {'int': 2944} |
| `chromeRendererMaxPssKb` | {'int': 2944} |
| `chromeRendererPssKb` | {'int': 2944} |
| `chromeRenderers` | {'int': 2944} |
| `chromeTabs` | {'int': 2944} |
| `chromeTabsProbedProfiles` | {'int': 2944} |
| `chromeUtilityPssKb` | {'int': 2944} |
| `desktopPssKb` | {'int': 2944} |
| `hostPssKb` | {'int': 2944} |
| `initMode` | {'str': 2944} |
| `kind` | {'str': 2944} |
| `memAvailableKb` | {'int': 2944} |
| `memTotalKb` | {'int': 2944} |
| `memoryTuning` | {'bool': 2944} |
| `otherPssKb` | {'int': 2944} |
| `processes` | {'int': 2944} |
| `pssFallbackProcesses` | {'int': 2944} |
| `pssShmemKb` | {'int': 2944} |
| `shmemKb` | {'int': 2944} |
| `systemdProcesses` | {'int': 2944} |
| `systemdPssKb` | {'int': 2944} |
| `tmpfsDevShmKb` | {'int': 2944} |
| `tmpfsOtherKb` | {'int': 2944} |
| `tmpfsRunKb` | {'int': 2944} |
| `tmpfsRunUserKb` | {'int': 2944} |
| `tmpfsTailnetKb` | {'int': 2944} |
| `tmpfsTotalUsedKb` | {'int': 2944} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2944} |
| `boundedLogPssKb` | {'int': 2944} |
| `boxNodeOtherPssKb` | {'int': 2944} |
| `boxSystemPssKb` | {'int': 2944} |
| `cookiePersistPssKb` | {'int': 2944} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2944} |
| `desktopOtherPssKb` | {'int': 2944} |
| `egressTunnelPssKb` | {'int': 2944} |
| `execDaemonPrimaryPssKb` | {'int': 2944} |
| `execDaemonWindowProcesses` | {'int': 2944} |
| `execDaemonWindowPssKb` | {'int': 2944} |
| `exitWatchPssKb` | {'int': 2944} |
| `kind` | {'str': 2944} |
| `memoryTuning` | {'bool': 2944} |
| `memoryWatchPssKb` | {'int': 2944} |
| `picomPssKb` | {'int': 2944} |
| `playwrightServerPssKb` | {'int': 2944} |
| `playwrightWorkerPssKb` | {'int': 2944} |
| `sandHostPssKb` | {'int': 2944} |
| `sessionSyncPssKb` | {'int': 2944} |
| `storeFusePssKb` | {'int': 2944} |
| `supervisorPssKb` | {'int': 2944} |
| `systemdJournaldPssKb` | {'int': 2944} |
| `systemdOtherPssKb` | {'int': 2944} |
| `trustAnchorsPssKb` | {'int': 2944} |
| `uaGovernorPssKb` | {'int': 2944} |
| `unrecognizedNodeProcesses` | {'int': 2944} |
| `unrecognizedNodePssKb` | {'int': 2944} |
| `unrecognizedOtherPssKb` | {'int': 2944} |
| `webBotAuthPssKb` | {'int': 2944} |
| `websockifyPssKb` | {'int': 2944} |
| `windowRouterPssKb` | {'int': 2944} |
| `x11vncPssKb` | {'int': 2944} |
| `xfcePanelPssKb` | {'int': 2944} |
| `xfwm4PssKb` | {'int': 2944} |
| `xvfbPssKb` | {'int': 2944} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 591} |
| `kind` | {'str': 591} |
| `source` | {'str': 591} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2944 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
