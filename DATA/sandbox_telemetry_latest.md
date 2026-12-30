# sandbox_telemetry_parse — 2026-12-30 18:28:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3482673 lines=4947
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2248 |
| `process_role_sample` | 2248 |
| `store_fuse_start` | 443 |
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
| `chromeBrowserPssKb` | {'int': 2248} |
| `chromeGpuPssKb` | {'int': 2248} |
| `chromeOtherPssKb` | {'int': 2248} |
| `chromeProcesses` | {'int': 2248} |
| `chromeProfiles` | {'int': 2248} |
| `chromeRendererMaxPssKb` | {'int': 2248} |
| `chromeRendererPssKb` | {'int': 2248} |
| `chromeRenderers` | {'int': 2248} |
| `chromeTabs` | {'int': 2248} |
| `chromeTabsProbedProfiles` | {'int': 2248} |
| `chromeUtilityPssKb` | {'int': 2248} |
| `desktopPssKb` | {'int': 2248} |
| `hostPssKb` | {'int': 2248} |
| `initMode` | {'str': 2248} |
| `kind` | {'str': 2248} |
| `memAvailableKb` | {'int': 2248} |
| `memTotalKb` | {'int': 2248} |
| `memoryTuning` | {'bool': 2248} |
| `otherPssKb` | {'int': 2248} |
| `processes` | {'int': 2248} |
| `pssFallbackProcesses` | {'int': 2248} |
| `pssShmemKb` | {'int': 2248} |
| `shmemKb` | {'int': 2248} |
| `systemdProcesses` | {'int': 2248} |
| `systemdPssKb` | {'int': 2248} |
| `tmpfsDevShmKb` | {'int': 2248} |
| `tmpfsOtherKb` | {'int': 2248} |
| `tmpfsRunKb` | {'int': 2248} |
| `tmpfsRunUserKb` | {'int': 2248} |
| `tmpfsTailnetKb` | {'int': 2248} |
| `tmpfsTotalUsedKb` | {'int': 2248} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2248} |
| `boundedLogPssKb` | {'int': 2248} |
| `boxNodeOtherPssKb` | {'int': 2248} |
| `boxSystemPssKb` | {'int': 2248} |
| `cookiePersistPssKb` | {'int': 2248} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2248} |
| `desktopOtherPssKb` | {'int': 2248} |
| `egressTunnelPssKb` | {'int': 2248} |
| `execDaemonPrimaryPssKb` | {'int': 2248} |
| `execDaemonWindowProcesses` | {'int': 2248} |
| `execDaemonWindowPssKb` | {'int': 2248} |
| `exitWatchPssKb` | {'int': 2248} |
| `kind` | {'str': 2248} |
| `memoryTuning` | {'bool': 2248} |
| `memoryWatchPssKb` | {'int': 2248} |
| `picomPssKb` | {'int': 2248} |
| `playwrightServerPssKb` | {'int': 2248} |
| `playwrightWorkerPssKb` | {'int': 2248} |
| `sandHostPssKb` | {'int': 2248} |
| `sessionSyncPssKb` | {'int': 2248} |
| `storeFusePssKb` | {'int': 2248} |
| `supervisorPssKb` | {'int': 2248} |
| `systemdJournaldPssKb` | {'int': 2248} |
| `systemdOtherPssKb` | {'int': 2248} |
| `trustAnchorsPssKb` | {'int': 2248} |
| `uaGovernorPssKb` | {'int': 2248} |
| `unrecognizedNodeProcesses` | {'int': 2248} |
| `unrecognizedNodePssKb` | {'int': 2248} |
| `unrecognizedOtherPssKb` | {'int': 2248} |
| `webBotAuthPssKb` | {'int': 2248} |
| `websockifyPssKb` | {'int': 2248} |
| `windowRouterPssKb` | {'int': 2248} |
| `x11vncPssKb` | {'int': 2248} |
| `xfcePanelPssKb` | {'int': 2248} |
| `xfwm4PssKb` | {'int': 2248} |
| `xvfbPssKb` | {'int': 2248} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 443} |
| `kind` | {'str': 443} |
| `source` | {'str': 443} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2248 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
