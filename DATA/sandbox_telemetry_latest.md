# sandbox_telemetry_parse — 2026-12-29 23:33:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2232434 lines=3171
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1441 |
| `process_role_sample` | 1441 |
| `store_fuse_start` | 281 |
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
| `chromeBrowserPssKb` | {'int': 1441} |
| `chromeGpuPssKb` | {'int': 1441} |
| `chromeOtherPssKb` | {'int': 1441} |
| `chromeProcesses` | {'int': 1441} |
| `chromeProfiles` | {'int': 1441} |
| `chromeRendererMaxPssKb` | {'int': 1441} |
| `chromeRendererPssKb` | {'int': 1441} |
| `chromeRenderers` | {'int': 1441} |
| `chromeTabs` | {'int': 1441} |
| `chromeTabsProbedProfiles` | {'int': 1441} |
| `chromeUtilityPssKb` | {'int': 1441} |
| `desktopPssKb` | {'int': 1441} |
| `hostPssKb` | {'int': 1441} |
| `initMode` | {'str': 1441} |
| `kind` | {'str': 1441} |
| `memAvailableKb` | {'int': 1441} |
| `memTotalKb` | {'int': 1441} |
| `memoryTuning` | {'bool': 1441} |
| `otherPssKb` | {'int': 1441} |
| `processes` | {'int': 1441} |
| `pssFallbackProcesses` | {'int': 1441} |
| `pssShmemKb` | {'int': 1441} |
| `shmemKb` | {'int': 1441} |
| `systemdProcesses` | {'int': 1441} |
| `systemdPssKb` | {'int': 1441} |
| `tmpfsDevShmKb` | {'int': 1441} |
| `tmpfsOtherKb` | {'int': 1441} |
| `tmpfsRunKb` | {'int': 1441} |
| `tmpfsRunUserKb` | {'int': 1441} |
| `tmpfsTailnetKb` | {'int': 1441} |
| `tmpfsTotalUsedKb` | {'int': 1441} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1441} |
| `boundedLogPssKb` | {'int': 1441} |
| `boxNodeOtherPssKb` | {'int': 1441} |
| `boxSystemPssKb` | {'int': 1441} |
| `cookiePersistPssKb` | {'int': 1441} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1441} |
| `desktopOtherPssKb` | {'int': 1441} |
| `egressTunnelPssKb` | {'int': 1441} |
| `execDaemonPrimaryPssKb` | {'int': 1441} |
| `execDaemonWindowProcesses` | {'int': 1441} |
| `execDaemonWindowPssKb` | {'int': 1441} |
| `exitWatchPssKb` | {'int': 1441} |
| `kind` | {'str': 1441} |
| `memoryTuning` | {'bool': 1441} |
| `memoryWatchPssKb` | {'int': 1441} |
| `picomPssKb` | {'int': 1441} |
| `playwrightServerPssKb` | {'int': 1441} |
| `playwrightWorkerPssKb` | {'int': 1441} |
| `sandHostPssKb` | {'int': 1441} |
| `sessionSyncPssKb` | {'int': 1441} |
| `storeFusePssKb` | {'int': 1441} |
| `supervisorPssKb` | {'int': 1441} |
| `systemdJournaldPssKb` | {'int': 1441} |
| `systemdOtherPssKb` | {'int': 1441} |
| `trustAnchorsPssKb` | {'int': 1441} |
| `uaGovernorPssKb` | {'int': 1441} |
| `unrecognizedNodeProcesses` | {'int': 1441} |
| `unrecognizedNodePssKb` | {'int': 1441} |
| `unrecognizedOtherPssKb` | {'int': 1441} |
| `webBotAuthPssKb` | {'int': 1441} |
| `websockifyPssKb` | {'int': 1441} |
| `windowRouterPssKb` | {'int': 1441} |
| `x11vncPssKb` | {'int': 1441} |
| `xfcePanelPssKb` | {'int': 1441} |
| `xfwm4PssKb` | {'int': 1441} |
| `xvfbPssKb` | {'int': 1441} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 281} |
| `kind` | {'str': 281} |
| `source` | {'str': 281} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1441 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
