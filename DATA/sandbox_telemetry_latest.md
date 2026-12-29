# sandbox_telemetry_parse — 2026-12-29 06:24:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1087209 lines=1556
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 701 |
| `process_role_sample` | 701 |
| `store_fuse_start` | 146 |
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
| `chromeBrowserPssKb` | {'int': 701} |
| `chromeGpuPssKb` | {'int': 701} |
| `chromeOtherPssKb` | {'int': 701} |
| `chromeProcesses` | {'int': 701} |
| `chromeProfiles` | {'int': 701} |
| `chromeRendererMaxPssKb` | {'int': 701} |
| `chromeRendererPssKb` | {'int': 701} |
| `chromeRenderers` | {'int': 701} |
| `chromeTabs` | {'int': 701} |
| `chromeTabsProbedProfiles` | {'int': 701} |
| `chromeUtilityPssKb` | {'int': 701} |
| `desktopPssKb` | {'int': 701} |
| `hostPssKb` | {'int': 701} |
| `initMode` | {'str': 701} |
| `kind` | {'str': 701} |
| `memAvailableKb` | {'int': 701} |
| `memTotalKb` | {'int': 701} |
| `memoryTuning` | {'bool': 701} |
| `otherPssKb` | {'int': 701} |
| `processes` | {'int': 701} |
| `pssFallbackProcesses` | {'int': 701} |
| `pssShmemKb` | {'int': 701} |
| `shmemKb` | {'int': 701} |
| `systemdProcesses` | {'int': 701} |
| `systemdPssKb` | {'int': 701} |
| `tmpfsDevShmKb` | {'int': 701} |
| `tmpfsOtherKb` | {'int': 701} |
| `tmpfsRunKb` | {'int': 701} |
| `tmpfsRunUserKb` | {'int': 701} |
| `tmpfsTailnetKb` | {'int': 701} |
| `tmpfsTotalUsedKb` | {'int': 701} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 701} |
| `boundedLogPssKb` | {'int': 701} |
| `boxNodeOtherPssKb` | {'int': 701} |
| `boxSystemPssKb` | {'int': 701} |
| `cookiePersistPssKb` | {'int': 701} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 701} |
| `desktopOtherPssKb` | {'int': 701} |
| `egressTunnelPssKb` | {'int': 701} |
| `execDaemonPrimaryPssKb` | {'int': 701} |
| `execDaemonWindowProcesses` | {'int': 701} |
| `execDaemonWindowPssKb` | {'int': 701} |
| `exitWatchPssKb` | {'int': 701} |
| `kind` | {'str': 701} |
| `memoryTuning` | {'bool': 701} |
| `memoryWatchPssKb` | {'int': 701} |
| `picomPssKb` | {'int': 701} |
| `playwrightServerPssKb` | {'int': 701} |
| `playwrightWorkerPssKb` | {'int': 701} |
| `sandHostPssKb` | {'int': 701} |
| `sessionSyncPssKb` | {'int': 701} |
| `storeFusePssKb` | {'int': 701} |
| `supervisorPssKb` | {'int': 701} |
| `systemdJournaldPssKb` | {'int': 701} |
| `systemdOtherPssKb` | {'int': 701} |
| `trustAnchorsPssKb` | {'int': 701} |
| `uaGovernorPssKb` | {'int': 701} |
| `unrecognizedNodeProcesses` | {'int': 701} |
| `unrecognizedNodePssKb` | {'int': 701} |
| `unrecognizedOtherPssKb` | {'int': 701} |
| `webBotAuthPssKb` | {'int': 701} |
| `websockifyPssKb` | {'int': 701} |
| `windowRouterPssKb` | {'int': 701} |
| `x11vncPssKb` | {'int': 701} |
| `xfcePanelPssKb` | {'int': 701} |
| `xfwm4PssKb` | {'int': 701} |
| `xvfbPssKb` | {'int': 701} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 146} |
| `kind` | {'str': 146} |
| `source` | {'str': 146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=701 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
