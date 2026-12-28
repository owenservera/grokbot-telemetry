# sandbox_telemetry_parse — 2026-12-29 00:26:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=687261 lines=987
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 443 |
| `process_role_sample` | 443 |
| `store_fuse_start` | 93 |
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
| `chromeBrowserPssKb` | {'int': 443} |
| `chromeGpuPssKb` | {'int': 443} |
| `chromeOtherPssKb` | {'int': 443} |
| `chromeProcesses` | {'int': 443} |
| `chromeProfiles` | {'int': 443} |
| `chromeRendererMaxPssKb` | {'int': 443} |
| `chromeRendererPssKb` | {'int': 443} |
| `chromeRenderers` | {'int': 443} |
| `chromeTabs` | {'int': 443} |
| `chromeTabsProbedProfiles` | {'int': 443} |
| `chromeUtilityPssKb` | {'int': 443} |
| `desktopPssKb` | {'int': 443} |
| `hostPssKb` | {'int': 443} |
| `initMode` | {'str': 443} |
| `kind` | {'str': 443} |
| `memAvailableKb` | {'int': 443} |
| `memTotalKb` | {'int': 443} |
| `memoryTuning` | {'bool': 443} |
| `otherPssKb` | {'int': 443} |
| `processes` | {'int': 443} |
| `pssFallbackProcesses` | {'int': 443} |
| `pssShmemKb` | {'int': 443} |
| `shmemKb` | {'int': 443} |
| `systemdProcesses` | {'int': 443} |
| `systemdPssKb` | {'int': 443} |
| `tmpfsDevShmKb` | {'int': 443} |
| `tmpfsOtherKb` | {'int': 443} |
| `tmpfsRunKb` | {'int': 443} |
| `tmpfsRunUserKb` | {'int': 443} |
| `tmpfsTailnetKb` | {'int': 443} |
| `tmpfsTotalUsedKb` | {'int': 443} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 443} |
| `boundedLogPssKb` | {'int': 443} |
| `boxNodeOtherPssKb` | {'int': 443} |
| `boxSystemPssKb` | {'int': 443} |
| `cookiePersistPssKb` | {'int': 443} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 443} |
| `desktopOtherPssKb` | {'int': 443} |
| `egressTunnelPssKb` | {'int': 443} |
| `execDaemonPrimaryPssKb` | {'int': 443} |
| `execDaemonWindowProcesses` | {'int': 443} |
| `execDaemonWindowPssKb` | {'int': 443} |
| `exitWatchPssKb` | {'int': 443} |
| `kind` | {'str': 443} |
| `memoryTuning` | {'bool': 443} |
| `memoryWatchPssKb` | {'int': 443} |
| `picomPssKb` | {'int': 443} |
| `playwrightServerPssKb` | {'int': 443} |
| `playwrightWorkerPssKb` | {'int': 443} |
| `sandHostPssKb` | {'int': 443} |
| `sessionSyncPssKb` | {'int': 443} |
| `storeFusePssKb` | {'int': 443} |
| `supervisorPssKb` | {'int': 443} |
| `systemdJournaldPssKb` | {'int': 443} |
| `systemdOtherPssKb` | {'int': 443} |
| `trustAnchorsPssKb` | {'int': 443} |
| `uaGovernorPssKb` | {'int': 443} |
| `unrecognizedNodeProcesses` | {'int': 443} |
| `unrecognizedNodePssKb` | {'int': 443} |
| `unrecognizedOtherPssKb` | {'int': 443} |
| `webBotAuthPssKb` | {'int': 443} |
| `websockifyPssKb` | {'int': 443} |
| `windowRouterPssKb` | {'int': 443} |
| `x11vncPssKb` | {'int': 443} |
| `xfcePanelPssKb` | {'int': 443} |
| `xfwm4PssKb` | {'int': 443} |
| `xvfbPssKb` | {'int': 443} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 93} |
| `kind` | {'str': 93} |
| `source` | {'str': 93} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=443 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
