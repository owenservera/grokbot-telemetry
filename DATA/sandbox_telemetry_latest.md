# sandbox_telemetry_parse — 2026-12-31 00:07:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3858090 lines=5485
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2490 |
| `process_role_sample` | 2490 |
| `store_fuse_start` | 493 |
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
| `chromeBrowserPssKb` | {'int': 2490} |
| `chromeGpuPssKb` | {'int': 2490} |
| `chromeOtherPssKb` | {'int': 2490} |
| `chromeProcesses` | {'int': 2490} |
| `chromeProfiles` | {'int': 2490} |
| `chromeRendererMaxPssKb` | {'int': 2490} |
| `chromeRendererPssKb` | {'int': 2490} |
| `chromeRenderers` | {'int': 2490} |
| `chromeTabs` | {'int': 2490} |
| `chromeTabsProbedProfiles` | {'int': 2490} |
| `chromeUtilityPssKb` | {'int': 2490} |
| `desktopPssKb` | {'int': 2490} |
| `hostPssKb` | {'int': 2490} |
| `initMode` | {'str': 2490} |
| `kind` | {'str': 2490} |
| `memAvailableKb` | {'int': 2490} |
| `memTotalKb` | {'int': 2490} |
| `memoryTuning` | {'bool': 2490} |
| `otherPssKb` | {'int': 2490} |
| `processes` | {'int': 2490} |
| `pssFallbackProcesses` | {'int': 2490} |
| `pssShmemKb` | {'int': 2490} |
| `shmemKb` | {'int': 2490} |
| `systemdProcesses` | {'int': 2490} |
| `systemdPssKb` | {'int': 2490} |
| `tmpfsDevShmKb` | {'int': 2490} |
| `tmpfsOtherKb` | {'int': 2490} |
| `tmpfsRunKb` | {'int': 2490} |
| `tmpfsRunUserKb` | {'int': 2490} |
| `tmpfsTailnetKb` | {'int': 2490} |
| `tmpfsTotalUsedKb` | {'int': 2490} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2490} |
| `boundedLogPssKb` | {'int': 2490} |
| `boxNodeOtherPssKb` | {'int': 2490} |
| `boxSystemPssKb` | {'int': 2490} |
| `cookiePersistPssKb` | {'int': 2490} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2490} |
| `desktopOtherPssKb` | {'int': 2490} |
| `egressTunnelPssKb` | {'int': 2490} |
| `execDaemonPrimaryPssKb` | {'int': 2490} |
| `execDaemonWindowProcesses` | {'int': 2490} |
| `execDaemonWindowPssKb` | {'int': 2490} |
| `exitWatchPssKb` | {'int': 2490} |
| `kind` | {'str': 2490} |
| `memoryTuning` | {'bool': 2490} |
| `memoryWatchPssKb` | {'int': 2490} |
| `picomPssKb` | {'int': 2490} |
| `playwrightServerPssKb` | {'int': 2490} |
| `playwrightWorkerPssKb` | {'int': 2490} |
| `sandHostPssKb` | {'int': 2490} |
| `sessionSyncPssKb` | {'int': 2490} |
| `storeFusePssKb` | {'int': 2490} |
| `supervisorPssKb` | {'int': 2490} |
| `systemdJournaldPssKb` | {'int': 2490} |
| `systemdOtherPssKb` | {'int': 2490} |
| `trustAnchorsPssKb` | {'int': 2490} |
| `uaGovernorPssKb` | {'int': 2490} |
| `unrecognizedNodeProcesses` | {'int': 2490} |
| `unrecognizedNodePssKb` | {'int': 2490} |
| `unrecognizedOtherPssKb` | {'int': 2490} |
| `webBotAuthPssKb` | {'int': 2490} |
| `websockifyPssKb` | {'int': 2490} |
| `windowRouterPssKb` | {'int': 2490} |
| `x11vncPssKb` | {'int': 2490} |
| `xfcePanelPssKb` | {'int': 2490} |
| `xfwm4PssKb` | {'int': 2490} |
| `xvfbPssKb` | {'int': 2490} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 493} |
| `kind` | {'str': 493} |
| `source` | {'str': 493} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2490 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
