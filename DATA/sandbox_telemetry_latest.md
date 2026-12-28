# sandbox_telemetry_parse — 2026-12-28 20:36:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=422262 lines=610
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 272 |
| `process_role_sample` | 272 |
| `store_fuse_start` | 58 |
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
| `chromeBrowserPssKb` | {'int': 272} |
| `chromeGpuPssKb` | {'int': 272} |
| `chromeOtherPssKb` | {'int': 272} |
| `chromeProcesses` | {'int': 272} |
| `chromeProfiles` | {'int': 272} |
| `chromeRendererMaxPssKb` | {'int': 272} |
| `chromeRendererPssKb` | {'int': 272} |
| `chromeRenderers` | {'int': 272} |
| `chromeTabs` | {'int': 272} |
| `chromeTabsProbedProfiles` | {'int': 272} |
| `chromeUtilityPssKb` | {'int': 272} |
| `desktopPssKb` | {'int': 272} |
| `hostPssKb` | {'int': 272} |
| `initMode` | {'str': 272} |
| `kind` | {'str': 272} |
| `memAvailableKb` | {'int': 272} |
| `memTotalKb` | {'int': 272} |
| `memoryTuning` | {'bool': 272} |
| `otherPssKb` | {'int': 272} |
| `processes` | {'int': 272} |
| `pssFallbackProcesses` | {'int': 272} |
| `pssShmemKb` | {'int': 272} |
| `shmemKb` | {'int': 272} |
| `systemdProcesses` | {'int': 272} |
| `systemdPssKb` | {'int': 272} |
| `tmpfsDevShmKb` | {'int': 272} |
| `tmpfsOtherKb` | {'int': 272} |
| `tmpfsRunKb` | {'int': 272} |
| `tmpfsRunUserKb` | {'int': 272} |
| `tmpfsTailnetKb` | {'int': 272} |
| `tmpfsTotalUsedKb` | {'int': 272} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 272} |
| `boundedLogPssKb` | {'int': 272} |
| `boxNodeOtherPssKb` | {'int': 272} |
| `boxSystemPssKb` | {'int': 272} |
| `cookiePersistPssKb` | {'int': 272} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 272} |
| `desktopOtherPssKb` | {'int': 272} |
| `egressTunnelPssKb` | {'int': 272} |
| `execDaemonPrimaryPssKb` | {'int': 272} |
| `execDaemonWindowProcesses` | {'int': 272} |
| `execDaemonWindowPssKb` | {'int': 272} |
| `exitWatchPssKb` | {'int': 272} |
| `kind` | {'str': 272} |
| `memoryTuning` | {'bool': 272} |
| `memoryWatchPssKb` | {'int': 272} |
| `picomPssKb` | {'int': 272} |
| `playwrightServerPssKb` | {'int': 272} |
| `playwrightWorkerPssKb` | {'int': 272} |
| `sandHostPssKb` | {'int': 272} |
| `sessionSyncPssKb` | {'int': 272} |
| `storeFusePssKb` | {'int': 272} |
| `supervisorPssKb` | {'int': 272} |
| `systemdJournaldPssKb` | {'int': 272} |
| `systemdOtherPssKb` | {'int': 272} |
| `trustAnchorsPssKb` | {'int': 272} |
| `uaGovernorPssKb` | {'int': 272} |
| `unrecognizedNodeProcesses` | {'int': 272} |
| `unrecognizedNodePssKb` | {'int': 272} |
| `unrecognizedOtherPssKb` | {'int': 272} |
| `webBotAuthPssKb` | {'int': 272} |
| `websockifyPssKb` | {'int': 272} |
| `windowRouterPssKb` | {'int': 272} |
| `x11vncPssKb` | {'int': 272} |
| `xfcePanelPssKb` | {'int': 272} |
| `xfwm4PssKb` | {'int': 272} |
| `xvfbPssKb` | {'int': 272} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 58} |
| `kind` | {'str': 58} |
| `source` | {'str': 58} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=272 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
