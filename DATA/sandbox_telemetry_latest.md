# sandbox_telemetry_parse — 2026-12-31 09:20:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4435040 lines=6312
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2862 |
| `process_role_sample` | 2862 |
| `store_fuse_start` | 576 |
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
| `chromeBrowserPssKb` | {'int': 2862} |
| `chromeGpuPssKb` | {'int': 2862} |
| `chromeOtherPssKb` | {'int': 2862} |
| `chromeProcesses` | {'int': 2862} |
| `chromeProfiles` | {'int': 2862} |
| `chromeRendererMaxPssKb` | {'int': 2862} |
| `chromeRendererPssKb` | {'int': 2862} |
| `chromeRenderers` | {'int': 2862} |
| `chromeTabs` | {'int': 2862} |
| `chromeTabsProbedProfiles` | {'int': 2862} |
| `chromeUtilityPssKb` | {'int': 2862} |
| `desktopPssKb` | {'int': 2862} |
| `hostPssKb` | {'int': 2862} |
| `initMode` | {'str': 2862} |
| `kind` | {'str': 2862} |
| `memAvailableKb` | {'int': 2862} |
| `memTotalKb` | {'int': 2862} |
| `memoryTuning` | {'bool': 2862} |
| `otherPssKb` | {'int': 2862} |
| `processes` | {'int': 2862} |
| `pssFallbackProcesses` | {'int': 2862} |
| `pssShmemKb` | {'int': 2862} |
| `shmemKb` | {'int': 2862} |
| `systemdProcesses` | {'int': 2862} |
| `systemdPssKb` | {'int': 2862} |
| `tmpfsDevShmKb` | {'int': 2862} |
| `tmpfsOtherKb` | {'int': 2862} |
| `tmpfsRunKb` | {'int': 2862} |
| `tmpfsRunUserKb` | {'int': 2862} |
| `tmpfsTailnetKb` | {'int': 2862} |
| `tmpfsTotalUsedKb` | {'int': 2862} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2862} |
| `boundedLogPssKb` | {'int': 2862} |
| `boxNodeOtherPssKb` | {'int': 2862} |
| `boxSystemPssKb` | {'int': 2862} |
| `cookiePersistPssKb` | {'int': 2862} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2862} |
| `desktopOtherPssKb` | {'int': 2862} |
| `egressTunnelPssKb` | {'int': 2862} |
| `execDaemonPrimaryPssKb` | {'int': 2862} |
| `execDaemonWindowProcesses` | {'int': 2862} |
| `execDaemonWindowPssKb` | {'int': 2862} |
| `exitWatchPssKb` | {'int': 2862} |
| `kind` | {'str': 2862} |
| `memoryTuning` | {'bool': 2862} |
| `memoryWatchPssKb` | {'int': 2862} |
| `picomPssKb` | {'int': 2862} |
| `playwrightServerPssKb` | {'int': 2862} |
| `playwrightWorkerPssKb` | {'int': 2862} |
| `sandHostPssKb` | {'int': 2862} |
| `sessionSyncPssKb` | {'int': 2862} |
| `storeFusePssKb` | {'int': 2862} |
| `supervisorPssKb` | {'int': 2862} |
| `systemdJournaldPssKb` | {'int': 2862} |
| `systemdOtherPssKb` | {'int': 2862} |
| `trustAnchorsPssKb` | {'int': 2862} |
| `uaGovernorPssKb` | {'int': 2862} |
| `unrecognizedNodeProcesses` | {'int': 2862} |
| `unrecognizedNodePssKb` | {'int': 2862} |
| `unrecognizedOtherPssKb` | {'int': 2862} |
| `webBotAuthPssKb` | {'int': 2862} |
| `websockifyPssKb` | {'int': 2862} |
| `windowRouterPssKb` | {'int': 2862} |
| `x11vncPssKb` | {'int': 2862} |
| `xfcePanelPssKb` | {'int': 2862} |
| `xfwm4PssKb` | {'int': 2862} |
| `xvfbPssKb` | {'int': 2862} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 576} |
| `kind` | {'str': 576} |
| `source` | {'str': 576} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2862 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
