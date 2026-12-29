# sandbox_telemetry_parse — 2026-12-29 12:00:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1461631 lines=2083
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 943 |
| `process_role_sample` | 943 |
| `store_fuse_start` | 189 |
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
| `chromeBrowserPssKb` | {'int': 943} |
| `chromeGpuPssKb` | {'int': 943} |
| `chromeOtherPssKb` | {'int': 943} |
| `chromeProcesses` | {'int': 943} |
| `chromeProfiles` | {'int': 943} |
| `chromeRendererMaxPssKb` | {'int': 943} |
| `chromeRendererPssKb` | {'int': 943} |
| `chromeRenderers` | {'int': 943} |
| `chromeTabs` | {'int': 943} |
| `chromeTabsProbedProfiles` | {'int': 943} |
| `chromeUtilityPssKb` | {'int': 943} |
| `desktopPssKb` | {'int': 943} |
| `hostPssKb` | {'int': 943} |
| `initMode` | {'str': 943} |
| `kind` | {'str': 943} |
| `memAvailableKb` | {'int': 943} |
| `memTotalKb` | {'int': 943} |
| `memoryTuning` | {'bool': 943} |
| `otherPssKb` | {'int': 943} |
| `processes` | {'int': 943} |
| `pssFallbackProcesses` | {'int': 943} |
| `pssShmemKb` | {'int': 943} |
| `shmemKb` | {'int': 943} |
| `systemdProcesses` | {'int': 943} |
| `systemdPssKb` | {'int': 943} |
| `tmpfsDevShmKb` | {'int': 943} |
| `tmpfsOtherKb` | {'int': 943} |
| `tmpfsRunKb` | {'int': 943} |
| `tmpfsRunUserKb` | {'int': 943} |
| `tmpfsTailnetKb` | {'int': 943} |
| `tmpfsTotalUsedKb` | {'int': 943} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 943} |
| `boundedLogPssKb` | {'int': 943} |
| `boxNodeOtherPssKb` | {'int': 943} |
| `boxSystemPssKb` | {'int': 943} |
| `cookiePersistPssKb` | {'int': 943} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 943} |
| `desktopOtherPssKb` | {'int': 943} |
| `egressTunnelPssKb` | {'int': 943} |
| `execDaemonPrimaryPssKb` | {'int': 943} |
| `execDaemonWindowProcesses` | {'int': 943} |
| `execDaemonWindowPssKb` | {'int': 943} |
| `exitWatchPssKb` | {'int': 943} |
| `kind` | {'str': 943} |
| `memoryTuning` | {'bool': 943} |
| `memoryWatchPssKb` | {'int': 943} |
| `picomPssKb` | {'int': 943} |
| `playwrightServerPssKb` | {'int': 943} |
| `playwrightWorkerPssKb` | {'int': 943} |
| `sandHostPssKb` | {'int': 943} |
| `sessionSyncPssKb` | {'int': 943} |
| `storeFusePssKb` | {'int': 943} |
| `supervisorPssKb` | {'int': 943} |
| `systemdJournaldPssKb` | {'int': 943} |
| `systemdOtherPssKb` | {'int': 943} |
| `trustAnchorsPssKb` | {'int': 943} |
| `uaGovernorPssKb` | {'int': 943} |
| `unrecognizedNodeProcesses` | {'int': 943} |
| `unrecognizedNodePssKb` | {'int': 943} |
| `unrecognizedOtherPssKb` | {'int': 943} |
| `webBotAuthPssKb` | {'int': 943} |
| `websockifyPssKb` | {'int': 943} |
| `windowRouterPssKb` | {'int': 943} |
| `x11vncPssKb` | {'int': 943} |
| `xfcePanelPssKb` | {'int': 943} |
| `xfwm4PssKb` | {'int': 943} |
| `xvfbPssKb` | {'int': 943} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 189} |
| `kind` | {'str': 189} |
| `source` | {'str': 189} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=943 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
