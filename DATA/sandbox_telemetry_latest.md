# sandbox_telemetry_parse — 2026-12-31 09:37:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4453747 lines=6340
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2874 |
| `process_role_sample` | 2874 |
| `store_fuse_start` | 580 |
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
| `chromeBrowserPssKb` | {'int': 2874} |
| `chromeGpuPssKb` | {'int': 2874} |
| `chromeOtherPssKb` | {'int': 2874} |
| `chromeProcesses` | {'int': 2874} |
| `chromeProfiles` | {'int': 2874} |
| `chromeRendererMaxPssKb` | {'int': 2874} |
| `chromeRendererPssKb` | {'int': 2874} |
| `chromeRenderers` | {'int': 2874} |
| `chromeTabs` | {'int': 2874} |
| `chromeTabsProbedProfiles` | {'int': 2874} |
| `chromeUtilityPssKb` | {'int': 2874} |
| `desktopPssKb` | {'int': 2874} |
| `hostPssKb` | {'int': 2874} |
| `initMode` | {'str': 2874} |
| `kind` | {'str': 2874} |
| `memAvailableKb` | {'int': 2874} |
| `memTotalKb` | {'int': 2874} |
| `memoryTuning` | {'bool': 2874} |
| `otherPssKb` | {'int': 2874} |
| `processes` | {'int': 2874} |
| `pssFallbackProcesses` | {'int': 2874} |
| `pssShmemKb` | {'int': 2874} |
| `shmemKb` | {'int': 2874} |
| `systemdProcesses` | {'int': 2874} |
| `systemdPssKb` | {'int': 2874} |
| `tmpfsDevShmKb` | {'int': 2874} |
| `tmpfsOtherKb` | {'int': 2874} |
| `tmpfsRunKb` | {'int': 2874} |
| `tmpfsRunUserKb` | {'int': 2874} |
| `tmpfsTailnetKb` | {'int': 2874} |
| `tmpfsTotalUsedKb` | {'int': 2874} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2874} |
| `boundedLogPssKb` | {'int': 2874} |
| `boxNodeOtherPssKb` | {'int': 2874} |
| `boxSystemPssKb` | {'int': 2874} |
| `cookiePersistPssKb` | {'int': 2874} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2874} |
| `desktopOtherPssKb` | {'int': 2874} |
| `egressTunnelPssKb` | {'int': 2874} |
| `execDaemonPrimaryPssKb` | {'int': 2874} |
| `execDaemonWindowProcesses` | {'int': 2874} |
| `execDaemonWindowPssKb` | {'int': 2874} |
| `exitWatchPssKb` | {'int': 2874} |
| `kind` | {'str': 2874} |
| `memoryTuning` | {'bool': 2874} |
| `memoryWatchPssKb` | {'int': 2874} |
| `picomPssKb` | {'int': 2874} |
| `playwrightServerPssKb` | {'int': 2874} |
| `playwrightWorkerPssKb` | {'int': 2874} |
| `sandHostPssKb` | {'int': 2874} |
| `sessionSyncPssKb` | {'int': 2874} |
| `storeFusePssKb` | {'int': 2874} |
| `supervisorPssKb` | {'int': 2874} |
| `systemdJournaldPssKb` | {'int': 2874} |
| `systemdOtherPssKb` | {'int': 2874} |
| `trustAnchorsPssKb` | {'int': 2874} |
| `uaGovernorPssKb` | {'int': 2874} |
| `unrecognizedNodeProcesses` | {'int': 2874} |
| `unrecognizedNodePssKb` | {'int': 2874} |
| `unrecognizedOtherPssKb` | {'int': 2874} |
| `webBotAuthPssKb` | {'int': 2874} |
| `websockifyPssKb` | {'int': 2874} |
| `windowRouterPssKb` | {'int': 2874} |
| `x11vncPssKb` | {'int': 2874} |
| `xfcePanelPssKb` | {'int': 2874} |
| `xfwm4PssKb` | {'int': 2874} |
| `xvfbPssKb` | {'int': 2874} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 580} |
| `kind` | {'str': 580} |
| `source` | {'str': 580} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2874 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
