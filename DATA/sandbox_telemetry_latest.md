# sandbox_telemetry_parse — 2026-12-30 16:10:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3332344 lines=4732
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2151 |
| `process_role_sample` | 2151 |
| `store_fuse_start` | 422 |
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
| `chromeBrowserPssKb` | {'int': 2151} |
| `chromeGpuPssKb` | {'int': 2151} |
| `chromeOtherPssKb` | {'int': 2151} |
| `chromeProcesses` | {'int': 2151} |
| `chromeProfiles` | {'int': 2151} |
| `chromeRendererMaxPssKb` | {'int': 2151} |
| `chromeRendererPssKb` | {'int': 2151} |
| `chromeRenderers` | {'int': 2151} |
| `chromeTabs` | {'int': 2151} |
| `chromeTabsProbedProfiles` | {'int': 2151} |
| `chromeUtilityPssKb` | {'int': 2151} |
| `desktopPssKb` | {'int': 2151} |
| `hostPssKb` | {'int': 2151} |
| `initMode` | {'str': 2151} |
| `kind` | {'str': 2151} |
| `memAvailableKb` | {'int': 2151} |
| `memTotalKb` | {'int': 2151} |
| `memoryTuning` | {'bool': 2151} |
| `otherPssKb` | {'int': 2151} |
| `processes` | {'int': 2151} |
| `pssFallbackProcesses` | {'int': 2151} |
| `pssShmemKb` | {'int': 2151} |
| `shmemKb` | {'int': 2151} |
| `systemdProcesses` | {'int': 2151} |
| `systemdPssKb` | {'int': 2151} |
| `tmpfsDevShmKb` | {'int': 2151} |
| `tmpfsOtherKb` | {'int': 2151} |
| `tmpfsRunKb` | {'int': 2151} |
| `tmpfsRunUserKb` | {'int': 2151} |
| `tmpfsTailnetKb` | {'int': 2151} |
| `tmpfsTotalUsedKb` | {'int': 2151} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2151} |
| `boundedLogPssKb` | {'int': 2151} |
| `boxNodeOtherPssKb` | {'int': 2151} |
| `boxSystemPssKb` | {'int': 2151} |
| `cookiePersistPssKb` | {'int': 2151} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2151} |
| `desktopOtherPssKb` | {'int': 2151} |
| `egressTunnelPssKb` | {'int': 2151} |
| `execDaemonPrimaryPssKb` | {'int': 2151} |
| `execDaemonWindowProcesses` | {'int': 2151} |
| `execDaemonWindowPssKb` | {'int': 2151} |
| `exitWatchPssKb` | {'int': 2151} |
| `kind` | {'str': 2151} |
| `memoryTuning` | {'bool': 2151} |
| `memoryWatchPssKb` | {'int': 2151} |
| `picomPssKb` | {'int': 2151} |
| `playwrightServerPssKb` | {'int': 2151} |
| `playwrightWorkerPssKb` | {'int': 2151} |
| `sandHostPssKb` | {'int': 2151} |
| `sessionSyncPssKb` | {'int': 2151} |
| `storeFusePssKb` | {'int': 2151} |
| `supervisorPssKb` | {'int': 2151} |
| `systemdJournaldPssKb` | {'int': 2151} |
| `systemdOtherPssKb` | {'int': 2151} |
| `trustAnchorsPssKb` | {'int': 2151} |
| `uaGovernorPssKb` | {'int': 2151} |
| `unrecognizedNodeProcesses` | {'int': 2151} |
| `unrecognizedNodePssKb` | {'int': 2151} |
| `unrecognizedOtherPssKb` | {'int': 2151} |
| `webBotAuthPssKb` | {'int': 2151} |
| `websockifyPssKb` | {'int': 2151} |
| `windowRouterPssKb` | {'int': 2151} |
| `x11vncPssKb` | {'int': 2151} |
| `xfcePanelPssKb` | {'int': 2151} |
| `xfwm4PssKb` | {'int': 2151} |
| `xvfbPssKb` | {'int': 2151} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 422} |
| `kind` | {'str': 422} |
| `source` | {'str': 422} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2151 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
