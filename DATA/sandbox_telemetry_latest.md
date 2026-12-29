# sandbox_telemetry_parse — 2026-12-29 12:31:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1494145 lines=2129
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 964 |
| `process_role_sample` | 964 |
| `store_fuse_start` | 193 |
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
| `chromeBrowserPssKb` | {'int': 964} |
| `chromeGpuPssKb` | {'int': 964} |
| `chromeOtherPssKb` | {'int': 964} |
| `chromeProcesses` | {'int': 964} |
| `chromeProfiles` | {'int': 964} |
| `chromeRendererMaxPssKb` | {'int': 964} |
| `chromeRendererPssKb` | {'int': 964} |
| `chromeRenderers` | {'int': 964} |
| `chromeTabs` | {'int': 964} |
| `chromeTabsProbedProfiles` | {'int': 964} |
| `chromeUtilityPssKb` | {'int': 964} |
| `desktopPssKb` | {'int': 964} |
| `hostPssKb` | {'int': 964} |
| `initMode` | {'str': 964} |
| `kind` | {'str': 964} |
| `memAvailableKb` | {'int': 964} |
| `memTotalKb` | {'int': 964} |
| `memoryTuning` | {'bool': 964} |
| `otherPssKb` | {'int': 964} |
| `processes` | {'int': 964} |
| `pssFallbackProcesses` | {'int': 964} |
| `pssShmemKb` | {'int': 964} |
| `shmemKb` | {'int': 964} |
| `systemdProcesses` | {'int': 964} |
| `systemdPssKb` | {'int': 964} |
| `tmpfsDevShmKb` | {'int': 964} |
| `tmpfsOtherKb` | {'int': 964} |
| `tmpfsRunKb` | {'int': 964} |
| `tmpfsRunUserKb` | {'int': 964} |
| `tmpfsTailnetKb` | {'int': 964} |
| `tmpfsTotalUsedKb` | {'int': 964} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 964} |
| `boundedLogPssKb` | {'int': 964} |
| `boxNodeOtherPssKb` | {'int': 964} |
| `boxSystemPssKb` | {'int': 964} |
| `cookiePersistPssKb` | {'int': 964} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 964} |
| `desktopOtherPssKb` | {'int': 964} |
| `egressTunnelPssKb` | {'int': 964} |
| `execDaemonPrimaryPssKb` | {'int': 964} |
| `execDaemonWindowProcesses` | {'int': 964} |
| `execDaemonWindowPssKb` | {'int': 964} |
| `exitWatchPssKb` | {'int': 964} |
| `kind` | {'str': 964} |
| `memoryTuning` | {'bool': 964} |
| `memoryWatchPssKb` | {'int': 964} |
| `picomPssKb` | {'int': 964} |
| `playwrightServerPssKb` | {'int': 964} |
| `playwrightWorkerPssKb` | {'int': 964} |
| `sandHostPssKb` | {'int': 964} |
| `sessionSyncPssKb` | {'int': 964} |
| `storeFusePssKb` | {'int': 964} |
| `supervisorPssKb` | {'int': 964} |
| `systemdJournaldPssKb` | {'int': 964} |
| `systemdOtherPssKb` | {'int': 964} |
| `trustAnchorsPssKb` | {'int': 964} |
| `uaGovernorPssKb` | {'int': 964} |
| `unrecognizedNodeProcesses` | {'int': 964} |
| `unrecognizedNodePssKb` | {'int': 964} |
| `unrecognizedOtherPssKb` | {'int': 964} |
| `webBotAuthPssKb` | {'int': 964} |
| `websockifyPssKb` | {'int': 964} |
| `windowRouterPssKb` | {'int': 964} |
| `x11vncPssKb` | {'int': 964} |
| `xfcePanelPssKb` | {'int': 964} |
| `xfwm4PssKb` | {'int': 964} |
| `xvfbPssKb` | {'int': 964} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 193} |
| `kind` | {'str': 193} |
| `source` | {'str': 193} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=964 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
