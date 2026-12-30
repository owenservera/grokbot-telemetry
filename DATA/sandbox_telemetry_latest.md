# sandbox_telemetry_parse — 2026-12-30 17:29:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3422262 lines=4861
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2209 |
| `process_role_sample` | 2209 |
| `store_fuse_start` | 435 |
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
| `chromeBrowserPssKb` | {'int': 2209} |
| `chromeGpuPssKb` | {'int': 2209} |
| `chromeOtherPssKb` | {'int': 2209} |
| `chromeProcesses` | {'int': 2209} |
| `chromeProfiles` | {'int': 2209} |
| `chromeRendererMaxPssKb` | {'int': 2209} |
| `chromeRendererPssKb` | {'int': 2209} |
| `chromeRenderers` | {'int': 2209} |
| `chromeTabs` | {'int': 2209} |
| `chromeTabsProbedProfiles` | {'int': 2209} |
| `chromeUtilityPssKb` | {'int': 2209} |
| `desktopPssKb` | {'int': 2209} |
| `hostPssKb` | {'int': 2209} |
| `initMode` | {'str': 2209} |
| `kind` | {'str': 2209} |
| `memAvailableKb` | {'int': 2209} |
| `memTotalKb` | {'int': 2209} |
| `memoryTuning` | {'bool': 2209} |
| `otherPssKb` | {'int': 2209} |
| `processes` | {'int': 2209} |
| `pssFallbackProcesses` | {'int': 2209} |
| `pssShmemKb` | {'int': 2209} |
| `shmemKb` | {'int': 2209} |
| `systemdProcesses` | {'int': 2209} |
| `systemdPssKb` | {'int': 2209} |
| `tmpfsDevShmKb` | {'int': 2209} |
| `tmpfsOtherKb` | {'int': 2209} |
| `tmpfsRunKb` | {'int': 2209} |
| `tmpfsRunUserKb` | {'int': 2209} |
| `tmpfsTailnetKb` | {'int': 2209} |
| `tmpfsTotalUsedKb` | {'int': 2209} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2209} |
| `boundedLogPssKb` | {'int': 2209} |
| `boxNodeOtherPssKb` | {'int': 2209} |
| `boxSystemPssKb` | {'int': 2209} |
| `cookiePersistPssKb` | {'int': 2209} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2209} |
| `desktopOtherPssKb` | {'int': 2209} |
| `egressTunnelPssKb` | {'int': 2209} |
| `execDaemonPrimaryPssKb` | {'int': 2209} |
| `execDaemonWindowProcesses` | {'int': 2209} |
| `execDaemonWindowPssKb` | {'int': 2209} |
| `exitWatchPssKb` | {'int': 2209} |
| `kind` | {'str': 2209} |
| `memoryTuning` | {'bool': 2209} |
| `memoryWatchPssKb` | {'int': 2209} |
| `picomPssKb` | {'int': 2209} |
| `playwrightServerPssKb` | {'int': 2209} |
| `playwrightWorkerPssKb` | {'int': 2209} |
| `sandHostPssKb` | {'int': 2209} |
| `sessionSyncPssKb` | {'int': 2209} |
| `storeFusePssKb` | {'int': 2209} |
| `supervisorPssKb` | {'int': 2209} |
| `systemdJournaldPssKb` | {'int': 2209} |
| `systemdOtherPssKb` | {'int': 2209} |
| `trustAnchorsPssKb` | {'int': 2209} |
| `uaGovernorPssKb` | {'int': 2209} |
| `unrecognizedNodeProcesses` | {'int': 2209} |
| `unrecognizedNodePssKb` | {'int': 2209} |
| `unrecognizedOtherPssKb` | {'int': 2209} |
| `webBotAuthPssKb` | {'int': 2209} |
| `websockifyPssKb` | {'int': 2209} |
| `windowRouterPssKb` | {'int': 2209} |
| `x11vncPssKb` | {'int': 2209} |
| `xfcePanelPssKb` | {'int': 2209} |
| `xfwm4PssKb` | {'int': 2209} |
| `xvfbPssKb` | {'int': 2209} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 435} |
| `kind` | {'str': 435} |
| `source` | {'str': 435} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2209 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
