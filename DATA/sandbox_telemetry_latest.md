# sandbox_telemetry_parse — 2026-12-29 07:23:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1159708 lines=1655
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 748 |
| `process_role_sample` | 748 |
| `store_fuse_start` | 151 |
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
| `chromeBrowserPssKb` | {'int': 748} |
| `chromeGpuPssKb` | {'int': 748} |
| `chromeOtherPssKb` | {'int': 748} |
| `chromeProcesses` | {'int': 748} |
| `chromeProfiles` | {'int': 748} |
| `chromeRendererMaxPssKb` | {'int': 748} |
| `chromeRendererPssKb` | {'int': 748} |
| `chromeRenderers` | {'int': 748} |
| `chromeTabs` | {'int': 748} |
| `chromeTabsProbedProfiles` | {'int': 748} |
| `chromeUtilityPssKb` | {'int': 748} |
| `desktopPssKb` | {'int': 748} |
| `hostPssKb` | {'int': 748} |
| `initMode` | {'str': 748} |
| `kind` | {'str': 748} |
| `memAvailableKb` | {'int': 748} |
| `memTotalKb` | {'int': 748} |
| `memoryTuning` | {'bool': 748} |
| `otherPssKb` | {'int': 748} |
| `processes` | {'int': 748} |
| `pssFallbackProcesses` | {'int': 748} |
| `pssShmemKb` | {'int': 748} |
| `shmemKb` | {'int': 748} |
| `systemdProcesses` | {'int': 748} |
| `systemdPssKb` | {'int': 748} |
| `tmpfsDevShmKb` | {'int': 748} |
| `tmpfsOtherKb` | {'int': 748} |
| `tmpfsRunKb` | {'int': 748} |
| `tmpfsRunUserKb` | {'int': 748} |
| `tmpfsTailnetKb` | {'int': 748} |
| `tmpfsTotalUsedKb` | {'int': 748} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 748} |
| `boundedLogPssKb` | {'int': 748} |
| `boxNodeOtherPssKb` | {'int': 748} |
| `boxSystemPssKb` | {'int': 748} |
| `cookiePersistPssKb` | {'int': 748} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 748} |
| `desktopOtherPssKb` | {'int': 748} |
| `egressTunnelPssKb` | {'int': 748} |
| `execDaemonPrimaryPssKb` | {'int': 748} |
| `execDaemonWindowProcesses` | {'int': 748} |
| `execDaemonWindowPssKb` | {'int': 748} |
| `exitWatchPssKb` | {'int': 748} |
| `kind` | {'str': 748} |
| `memoryTuning` | {'bool': 748} |
| `memoryWatchPssKb` | {'int': 748} |
| `picomPssKb` | {'int': 748} |
| `playwrightServerPssKb` | {'int': 748} |
| `playwrightWorkerPssKb` | {'int': 748} |
| `sandHostPssKb` | {'int': 748} |
| `sessionSyncPssKb` | {'int': 748} |
| `storeFusePssKb` | {'int': 748} |
| `supervisorPssKb` | {'int': 748} |
| `systemdJournaldPssKb` | {'int': 748} |
| `systemdOtherPssKb` | {'int': 748} |
| `trustAnchorsPssKb` | {'int': 748} |
| `uaGovernorPssKb` | {'int': 748} |
| `unrecognizedNodeProcesses` | {'int': 748} |
| `unrecognizedNodePssKb` | {'int': 748} |
| `unrecognizedOtherPssKb` | {'int': 748} |
| `webBotAuthPssKb` | {'int': 748} |
| `websockifyPssKb` | {'int': 748} |
| `windowRouterPssKb` | {'int': 748} |
| `x11vncPssKb` | {'int': 748} |
| `xfcePanelPssKb` | {'int': 748} |
| `xfwm4PssKb` | {'int': 748} |
| `xvfbPssKb` | {'int': 748} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 151} |
| `kind` | {'str': 151} |
| `source` | {'str': 151} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=748 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
