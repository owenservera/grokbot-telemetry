# sandbox_telemetry_parse — 2026-12-30 11:19:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3010007 lines=4274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1943 |
| `process_role_sample` | 1943 |
| `store_fuse_start` | 380 |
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
| `chromeBrowserPssKb` | {'int': 1943} |
| `chromeGpuPssKb` | {'int': 1943} |
| `chromeOtherPssKb` | {'int': 1943} |
| `chromeProcesses` | {'int': 1943} |
| `chromeProfiles` | {'int': 1943} |
| `chromeRendererMaxPssKb` | {'int': 1943} |
| `chromeRendererPssKb` | {'int': 1943} |
| `chromeRenderers` | {'int': 1943} |
| `chromeTabs` | {'int': 1943} |
| `chromeTabsProbedProfiles` | {'int': 1943} |
| `chromeUtilityPssKb` | {'int': 1943} |
| `desktopPssKb` | {'int': 1943} |
| `hostPssKb` | {'int': 1943} |
| `initMode` | {'str': 1943} |
| `kind` | {'str': 1943} |
| `memAvailableKb` | {'int': 1943} |
| `memTotalKb` | {'int': 1943} |
| `memoryTuning` | {'bool': 1943} |
| `otherPssKb` | {'int': 1943} |
| `processes` | {'int': 1943} |
| `pssFallbackProcesses` | {'int': 1943} |
| `pssShmemKb` | {'int': 1943} |
| `shmemKb` | {'int': 1943} |
| `systemdProcesses` | {'int': 1943} |
| `systemdPssKb` | {'int': 1943} |
| `tmpfsDevShmKb` | {'int': 1943} |
| `tmpfsOtherKb` | {'int': 1943} |
| `tmpfsRunKb` | {'int': 1943} |
| `tmpfsRunUserKb` | {'int': 1943} |
| `tmpfsTailnetKb` | {'int': 1943} |
| `tmpfsTotalUsedKb` | {'int': 1943} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1943} |
| `boundedLogPssKb` | {'int': 1943} |
| `boxNodeOtherPssKb` | {'int': 1943} |
| `boxSystemPssKb` | {'int': 1943} |
| `cookiePersistPssKb` | {'int': 1943} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1943} |
| `desktopOtherPssKb` | {'int': 1943} |
| `egressTunnelPssKb` | {'int': 1943} |
| `execDaemonPrimaryPssKb` | {'int': 1943} |
| `execDaemonWindowProcesses` | {'int': 1943} |
| `execDaemonWindowPssKb` | {'int': 1943} |
| `exitWatchPssKb` | {'int': 1943} |
| `kind` | {'str': 1943} |
| `memoryTuning` | {'bool': 1943} |
| `memoryWatchPssKb` | {'int': 1943} |
| `picomPssKb` | {'int': 1943} |
| `playwrightServerPssKb` | {'int': 1943} |
| `playwrightWorkerPssKb` | {'int': 1943} |
| `sandHostPssKb` | {'int': 1943} |
| `sessionSyncPssKb` | {'int': 1943} |
| `storeFusePssKb` | {'int': 1943} |
| `supervisorPssKb` | {'int': 1943} |
| `systemdJournaldPssKb` | {'int': 1943} |
| `systemdOtherPssKb` | {'int': 1943} |
| `trustAnchorsPssKb` | {'int': 1943} |
| `uaGovernorPssKb` | {'int': 1943} |
| `unrecognizedNodeProcesses` | {'int': 1943} |
| `unrecognizedNodePssKb` | {'int': 1943} |
| `unrecognizedOtherPssKb` | {'int': 1943} |
| `webBotAuthPssKb` | {'int': 1943} |
| `websockifyPssKb` | {'int': 1943} |
| `windowRouterPssKb` | {'int': 1943} |
| `x11vncPssKb` | {'int': 1943} |
| `xfcePanelPssKb` | {'int': 1943} |
| `xfwm4PssKb` | {'int': 1943} |
| `xvfbPssKb` | {'int': 1943} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 380} |
| `kind` | {'str': 380} |
| `source` | {'str': 380} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1943 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
