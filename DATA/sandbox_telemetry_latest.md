# sandbox_telemetry_parse — 2026-12-29 09:28:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1290980 lines=1837
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 833 |
| `process_role_sample` | 833 |
| `store_fuse_start` | 163 |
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
| `chromeBrowserPssKb` | {'int': 833} |
| `chromeGpuPssKb` | {'int': 833} |
| `chromeOtherPssKb` | {'int': 833} |
| `chromeProcesses` | {'int': 833} |
| `chromeProfiles` | {'int': 833} |
| `chromeRendererMaxPssKb` | {'int': 833} |
| `chromeRendererPssKb` | {'int': 833} |
| `chromeRenderers` | {'int': 833} |
| `chromeTabs` | {'int': 833} |
| `chromeTabsProbedProfiles` | {'int': 833} |
| `chromeUtilityPssKb` | {'int': 833} |
| `desktopPssKb` | {'int': 833} |
| `hostPssKb` | {'int': 833} |
| `initMode` | {'str': 833} |
| `kind` | {'str': 833} |
| `memAvailableKb` | {'int': 833} |
| `memTotalKb` | {'int': 833} |
| `memoryTuning` | {'bool': 833} |
| `otherPssKb` | {'int': 833} |
| `processes` | {'int': 833} |
| `pssFallbackProcesses` | {'int': 833} |
| `pssShmemKb` | {'int': 833} |
| `shmemKb` | {'int': 833} |
| `systemdProcesses` | {'int': 833} |
| `systemdPssKb` | {'int': 833} |
| `tmpfsDevShmKb` | {'int': 833} |
| `tmpfsOtherKb` | {'int': 833} |
| `tmpfsRunKb` | {'int': 833} |
| `tmpfsRunUserKb` | {'int': 833} |
| `tmpfsTailnetKb` | {'int': 833} |
| `tmpfsTotalUsedKb` | {'int': 833} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 833} |
| `boundedLogPssKb` | {'int': 833} |
| `boxNodeOtherPssKb` | {'int': 833} |
| `boxSystemPssKb` | {'int': 833} |
| `cookiePersistPssKb` | {'int': 833} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 833} |
| `desktopOtherPssKb` | {'int': 833} |
| `egressTunnelPssKb` | {'int': 833} |
| `execDaemonPrimaryPssKb` | {'int': 833} |
| `execDaemonWindowProcesses` | {'int': 833} |
| `execDaemonWindowPssKb` | {'int': 833} |
| `exitWatchPssKb` | {'int': 833} |
| `kind` | {'str': 833} |
| `memoryTuning` | {'bool': 833} |
| `memoryWatchPssKb` | {'int': 833} |
| `picomPssKb` | {'int': 833} |
| `playwrightServerPssKb` | {'int': 833} |
| `playwrightWorkerPssKb` | {'int': 833} |
| `sandHostPssKb` | {'int': 833} |
| `sessionSyncPssKb` | {'int': 833} |
| `storeFusePssKb` | {'int': 833} |
| `supervisorPssKb` | {'int': 833} |
| `systemdJournaldPssKb` | {'int': 833} |
| `systemdOtherPssKb` | {'int': 833} |
| `trustAnchorsPssKb` | {'int': 833} |
| `uaGovernorPssKb` | {'int': 833} |
| `unrecognizedNodeProcesses` | {'int': 833} |
| `unrecognizedNodePssKb` | {'int': 833} |
| `unrecognizedOtherPssKb` | {'int': 833} |
| `webBotAuthPssKb` | {'int': 833} |
| `websockifyPssKb` | {'int': 833} |
| `windowRouterPssKb` | {'int': 833} |
| `x11vncPssKb` | {'int': 833} |
| `xfcePanelPssKb` | {'int': 833} |
| `xfwm4PssKb` | {'int': 833} |
| `xvfbPssKb` | {'int': 833} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 163} |
| `kind` | {'str': 163} |
| `source` | {'str': 163} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=833 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
