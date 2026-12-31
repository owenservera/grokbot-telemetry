# sandbox_telemetry_parse — 2026-12-31 14:45:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4801011 lines=6836
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3098 |
| `process_role_sample` | 3098 |
| `store_fuse_start` | 628 |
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
| `chromeBrowserPssKb` | {'int': 3098} |
| `chromeGpuPssKb` | {'int': 3098} |
| `chromeOtherPssKb` | {'int': 3098} |
| `chromeProcesses` | {'int': 3098} |
| `chromeProfiles` | {'int': 3098} |
| `chromeRendererMaxPssKb` | {'int': 3098} |
| `chromeRendererPssKb` | {'int': 3098} |
| `chromeRenderers` | {'int': 3098} |
| `chromeTabs` | {'int': 3098} |
| `chromeTabsProbedProfiles` | {'int': 3098} |
| `chromeUtilityPssKb` | {'int': 3098} |
| `desktopPssKb` | {'int': 3098} |
| `hostPssKb` | {'int': 3098} |
| `initMode` | {'str': 3098} |
| `kind` | {'str': 3098} |
| `memAvailableKb` | {'int': 3098} |
| `memTotalKb` | {'int': 3098} |
| `memoryTuning` | {'bool': 3098} |
| `otherPssKb` | {'int': 3098} |
| `processes` | {'int': 3098} |
| `pssFallbackProcesses` | {'int': 3098} |
| `pssShmemKb` | {'int': 3098} |
| `shmemKb` | {'int': 3098} |
| `systemdProcesses` | {'int': 3098} |
| `systemdPssKb` | {'int': 3098} |
| `tmpfsDevShmKb` | {'int': 3098} |
| `tmpfsOtherKb` | {'int': 3098} |
| `tmpfsRunKb` | {'int': 3098} |
| `tmpfsRunUserKb` | {'int': 3098} |
| `tmpfsTailnetKb` | {'int': 3098} |
| `tmpfsTotalUsedKb` | {'int': 3098} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3098} |
| `boundedLogPssKb` | {'int': 3098} |
| `boxNodeOtherPssKb` | {'int': 3098} |
| `boxSystemPssKb` | {'int': 3098} |
| `cookiePersistPssKb` | {'int': 3098} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3098} |
| `desktopOtherPssKb` | {'int': 3098} |
| `egressTunnelPssKb` | {'int': 3098} |
| `execDaemonPrimaryPssKb` | {'int': 3098} |
| `execDaemonWindowProcesses` | {'int': 3098} |
| `execDaemonWindowPssKb` | {'int': 3098} |
| `exitWatchPssKb` | {'int': 3098} |
| `kind` | {'str': 3098} |
| `memoryTuning` | {'bool': 3098} |
| `memoryWatchPssKb` | {'int': 3098} |
| `picomPssKb` | {'int': 3098} |
| `playwrightServerPssKb` | {'int': 3098} |
| `playwrightWorkerPssKb` | {'int': 3098} |
| `sandHostPssKb` | {'int': 3098} |
| `sessionSyncPssKb` | {'int': 3098} |
| `storeFusePssKb` | {'int': 3098} |
| `supervisorPssKb` | {'int': 3098} |
| `systemdJournaldPssKb` | {'int': 3098} |
| `systemdOtherPssKb` | {'int': 3098} |
| `trustAnchorsPssKb` | {'int': 3098} |
| `uaGovernorPssKb` | {'int': 3098} |
| `unrecognizedNodeProcesses` | {'int': 3098} |
| `unrecognizedNodePssKb` | {'int': 3098} |
| `unrecognizedOtherPssKb` | {'int': 3098} |
| `webBotAuthPssKb` | {'int': 3098} |
| `websockifyPssKb` | {'int': 3098} |
| `windowRouterPssKb` | {'int': 3098} |
| `x11vncPssKb` | {'int': 3098} |
| `xfcePanelPssKb` | {'int': 3098} |
| `xfwm4PssKb` | {'int': 3098} |
| `xvfbPssKb` | {'int': 3098} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 628} |
| `kind` | {'str': 628} |
| `source` | {'str': 628} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3098 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
