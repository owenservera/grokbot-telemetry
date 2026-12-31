# sandbox_telemetry_parse — 2026-12-31 16:02:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4883181 lines=6954
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3151 |
| `process_role_sample` | 3151 |
| `store_fuse_start` | 640 |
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
| `chromeBrowserPssKb` | {'int': 3151} |
| `chromeGpuPssKb` | {'int': 3151} |
| `chromeOtherPssKb` | {'int': 3151} |
| `chromeProcesses` | {'int': 3151} |
| `chromeProfiles` | {'int': 3151} |
| `chromeRendererMaxPssKb` | {'int': 3151} |
| `chromeRendererPssKb` | {'int': 3151} |
| `chromeRenderers` | {'int': 3151} |
| `chromeTabs` | {'int': 3151} |
| `chromeTabsProbedProfiles` | {'int': 3151} |
| `chromeUtilityPssKb` | {'int': 3151} |
| `desktopPssKb` | {'int': 3151} |
| `hostPssKb` | {'int': 3151} |
| `initMode` | {'str': 3151} |
| `kind` | {'str': 3151} |
| `memAvailableKb` | {'int': 3151} |
| `memTotalKb` | {'int': 3151} |
| `memoryTuning` | {'bool': 3151} |
| `otherPssKb` | {'int': 3151} |
| `processes` | {'int': 3151} |
| `pssFallbackProcesses` | {'int': 3151} |
| `pssShmemKb` | {'int': 3151} |
| `shmemKb` | {'int': 3151} |
| `systemdProcesses` | {'int': 3151} |
| `systemdPssKb` | {'int': 3151} |
| `tmpfsDevShmKb` | {'int': 3151} |
| `tmpfsOtherKb` | {'int': 3151} |
| `tmpfsRunKb` | {'int': 3151} |
| `tmpfsRunUserKb` | {'int': 3151} |
| `tmpfsTailnetKb` | {'int': 3151} |
| `tmpfsTotalUsedKb` | {'int': 3151} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3151} |
| `boundedLogPssKb` | {'int': 3151} |
| `boxNodeOtherPssKb` | {'int': 3151} |
| `boxSystemPssKb` | {'int': 3151} |
| `cookiePersistPssKb` | {'int': 3151} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3151} |
| `desktopOtherPssKb` | {'int': 3151} |
| `egressTunnelPssKb` | {'int': 3151} |
| `execDaemonPrimaryPssKb` | {'int': 3151} |
| `execDaemonWindowProcesses` | {'int': 3151} |
| `execDaemonWindowPssKb` | {'int': 3151} |
| `exitWatchPssKb` | {'int': 3151} |
| `kind` | {'str': 3151} |
| `memoryTuning` | {'bool': 3151} |
| `memoryWatchPssKb` | {'int': 3151} |
| `picomPssKb` | {'int': 3151} |
| `playwrightServerPssKb` | {'int': 3151} |
| `playwrightWorkerPssKb` | {'int': 3151} |
| `sandHostPssKb` | {'int': 3151} |
| `sessionSyncPssKb` | {'int': 3151} |
| `storeFusePssKb` | {'int': 3151} |
| `supervisorPssKb` | {'int': 3151} |
| `systemdJournaldPssKb` | {'int': 3151} |
| `systemdOtherPssKb` | {'int': 3151} |
| `trustAnchorsPssKb` | {'int': 3151} |
| `uaGovernorPssKb` | {'int': 3151} |
| `unrecognizedNodeProcesses` | {'int': 3151} |
| `unrecognizedNodePssKb` | {'int': 3151} |
| `unrecognizedOtherPssKb` | {'int': 3151} |
| `webBotAuthPssKb` | {'int': 3151} |
| `websockifyPssKb` | {'int': 3151} |
| `windowRouterPssKb` | {'int': 3151} |
| `x11vncPssKb` | {'int': 3151} |
| `xfcePanelPssKb` | {'int': 3151} |
| `xfwm4PssKb` | {'int': 3151} |
| `xvfbPssKb` | {'int': 3151} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 640} |
| `kind` | {'str': 640} |
| `source` | {'str': 640} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3151 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
