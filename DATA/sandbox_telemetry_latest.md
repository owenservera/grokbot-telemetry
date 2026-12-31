# sandbox_telemetry_parse — 2026-12-31 07:26:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4323277 lines=6151
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2790 |
| `process_role_sample` | 2790 |
| `store_fuse_start` | 559 |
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
| `chromeBrowserPssKb` | {'int': 2790} |
| `chromeGpuPssKb` | {'int': 2790} |
| `chromeOtherPssKb` | {'int': 2790} |
| `chromeProcesses` | {'int': 2790} |
| `chromeProfiles` | {'int': 2790} |
| `chromeRendererMaxPssKb` | {'int': 2790} |
| `chromeRendererPssKb` | {'int': 2790} |
| `chromeRenderers` | {'int': 2790} |
| `chromeTabs` | {'int': 2790} |
| `chromeTabsProbedProfiles` | {'int': 2790} |
| `chromeUtilityPssKb` | {'int': 2790} |
| `desktopPssKb` | {'int': 2790} |
| `hostPssKb` | {'int': 2790} |
| `initMode` | {'str': 2790} |
| `kind` | {'str': 2790} |
| `memAvailableKb` | {'int': 2790} |
| `memTotalKb` | {'int': 2790} |
| `memoryTuning` | {'bool': 2790} |
| `otherPssKb` | {'int': 2790} |
| `processes` | {'int': 2790} |
| `pssFallbackProcesses` | {'int': 2790} |
| `pssShmemKb` | {'int': 2790} |
| `shmemKb` | {'int': 2790} |
| `systemdProcesses` | {'int': 2790} |
| `systemdPssKb` | {'int': 2790} |
| `tmpfsDevShmKb` | {'int': 2790} |
| `tmpfsOtherKb` | {'int': 2790} |
| `tmpfsRunKb` | {'int': 2790} |
| `tmpfsRunUserKb` | {'int': 2790} |
| `tmpfsTailnetKb` | {'int': 2790} |
| `tmpfsTotalUsedKb` | {'int': 2790} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2790} |
| `boundedLogPssKb` | {'int': 2790} |
| `boxNodeOtherPssKb` | {'int': 2790} |
| `boxSystemPssKb` | {'int': 2790} |
| `cookiePersistPssKb` | {'int': 2790} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2790} |
| `desktopOtherPssKb` | {'int': 2790} |
| `egressTunnelPssKb` | {'int': 2790} |
| `execDaemonPrimaryPssKb` | {'int': 2790} |
| `execDaemonWindowProcesses` | {'int': 2790} |
| `execDaemonWindowPssKb` | {'int': 2790} |
| `exitWatchPssKb` | {'int': 2790} |
| `kind` | {'str': 2790} |
| `memoryTuning` | {'bool': 2790} |
| `memoryWatchPssKb` | {'int': 2790} |
| `picomPssKb` | {'int': 2790} |
| `playwrightServerPssKb` | {'int': 2790} |
| `playwrightWorkerPssKb` | {'int': 2790} |
| `sandHostPssKb` | {'int': 2790} |
| `sessionSyncPssKb` | {'int': 2790} |
| `storeFusePssKb` | {'int': 2790} |
| `supervisorPssKb` | {'int': 2790} |
| `systemdJournaldPssKb` | {'int': 2790} |
| `systemdOtherPssKb` | {'int': 2790} |
| `trustAnchorsPssKb` | {'int': 2790} |
| `uaGovernorPssKb` | {'int': 2790} |
| `unrecognizedNodeProcesses` | {'int': 2790} |
| `unrecognizedNodePssKb` | {'int': 2790} |
| `unrecognizedOtherPssKb` | {'int': 2790} |
| `webBotAuthPssKb` | {'int': 2790} |
| `websockifyPssKb` | {'int': 2790} |
| `windowRouterPssKb` | {'int': 2790} |
| `x11vncPssKb` | {'int': 2790} |
| `xfcePanelPssKb` | {'int': 2790} |
| `xfwm4PssKb` | {'int': 2790} |
| `xvfbPssKb` | {'int': 2790} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 559} |
| `kind` | {'str': 559} |
| `source` | {'str': 559} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2790 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
