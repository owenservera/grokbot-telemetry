# sandbox_telemetry_parse — 2026-12-30 08:22:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2828394 lines=4012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1826 |
| `process_role_sample` | 1826 |
| `store_fuse_start` | 352 |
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
| `chromeBrowserPssKb` | {'int': 1826} |
| `chromeGpuPssKb` | {'int': 1826} |
| `chromeOtherPssKb` | {'int': 1826} |
| `chromeProcesses` | {'int': 1826} |
| `chromeProfiles` | {'int': 1826} |
| `chromeRendererMaxPssKb` | {'int': 1826} |
| `chromeRendererPssKb` | {'int': 1826} |
| `chromeRenderers` | {'int': 1826} |
| `chromeTabs` | {'int': 1826} |
| `chromeTabsProbedProfiles` | {'int': 1826} |
| `chromeUtilityPssKb` | {'int': 1826} |
| `desktopPssKb` | {'int': 1826} |
| `hostPssKb` | {'int': 1826} |
| `initMode` | {'str': 1826} |
| `kind` | {'str': 1826} |
| `memAvailableKb` | {'int': 1826} |
| `memTotalKb` | {'int': 1826} |
| `memoryTuning` | {'bool': 1826} |
| `otherPssKb` | {'int': 1826} |
| `processes` | {'int': 1826} |
| `pssFallbackProcesses` | {'int': 1826} |
| `pssShmemKb` | {'int': 1826} |
| `shmemKb` | {'int': 1826} |
| `systemdProcesses` | {'int': 1826} |
| `systemdPssKb` | {'int': 1826} |
| `tmpfsDevShmKb` | {'int': 1826} |
| `tmpfsOtherKb` | {'int': 1826} |
| `tmpfsRunKb` | {'int': 1826} |
| `tmpfsRunUserKb` | {'int': 1826} |
| `tmpfsTailnetKb` | {'int': 1826} |
| `tmpfsTotalUsedKb` | {'int': 1826} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1826} |
| `boundedLogPssKb` | {'int': 1826} |
| `boxNodeOtherPssKb` | {'int': 1826} |
| `boxSystemPssKb` | {'int': 1826} |
| `cookiePersistPssKb` | {'int': 1826} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1826} |
| `desktopOtherPssKb` | {'int': 1826} |
| `egressTunnelPssKb` | {'int': 1826} |
| `execDaemonPrimaryPssKb` | {'int': 1826} |
| `execDaemonWindowProcesses` | {'int': 1826} |
| `execDaemonWindowPssKb` | {'int': 1826} |
| `exitWatchPssKb` | {'int': 1826} |
| `kind` | {'str': 1826} |
| `memoryTuning` | {'bool': 1826} |
| `memoryWatchPssKb` | {'int': 1826} |
| `picomPssKb` | {'int': 1826} |
| `playwrightServerPssKb` | {'int': 1826} |
| `playwrightWorkerPssKb` | {'int': 1826} |
| `sandHostPssKb` | {'int': 1826} |
| `sessionSyncPssKb` | {'int': 1826} |
| `storeFusePssKb` | {'int': 1826} |
| `supervisorPssKb` | {'int': 1826} |
| `systemdJournaldPssKb` | {'int': 1826} |
| `systemdOtherPssKb` | {'int': 1826} |
| `trustAnchorsPssKb` | {'int': 1826} |
| `uaGovernorPssKb` | {'int': 1826} |
| `unrecognizedNodeProcesses` | {'int': 1826} |
| `unrecognizedNodePssKb` | {'int': 1826} |
| `unrecognizedOtherPssKb` | {'int': 1826} |
| `webBotAuthPssKb` | {'int': 1826} |
| `websockifyPssKb` | {'int': 1826} |
| `windowRouterPssKb` | {'int': 1826} |
| `x11vncPssKb` | {'int': 1826} |
| `xfcePanelPssKb` | {'int': 1826} |
| `xfwm4PssKb` | {'int': 1826} |
| `xvfbPssKb` | {'int': 1826} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 352} |
| `kind` | {'str': 352} |
| `source` | {'str': 352} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1826 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
