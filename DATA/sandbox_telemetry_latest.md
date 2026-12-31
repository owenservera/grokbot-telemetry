# sandbox_telemetry_parse — 2026-12-31 08:31:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4389938 lines=6246
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2833 |
| `process_role_sample` | 2833 |
| `store_fuse_start` | 568 |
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
| `chromeBrowserPssKb` | {'int': 2833} |
| `chromeGpuPssKb` | {'int': 2833} |
| `chromeOtherPssKb` | {'int': 2833} |
| `chromeProcesses` | {'int': 2833} |
| `chromeProfiles` | {'int': 2833} |
| `chromeRendererMaxPssKb` | {'int': 2833} |
| `chromeRendererPssKb` | {'int': 2833} |
| `chromeRenderers` | {'int': 2833} |
| `chromeTabs` | {'int': 2833} |
| `chromeTabsProbedProfiles` | {'int': 2833} |
| `chromeUtilityPssKb` | {'int': 2833} |
| `desktopPssKb` | {'int': 2833} |
| `hostPssKb` | {'int': 2833} |
| `initMode` | {'str': 2833} |
| `kind` | {'str': 2833} |
| `memAvailableKb` | {'int': 2833} |
| `memTotalKb` | {'int': 2833} |
| `memoryTuning` | {'bool': 2833} |
| `otherPssKb` | {'int': 2833} |
| `processes` | {'int': 2833} |
| `pssFallbackProcesses` | {'int': 2833} |
| `pssShmemKb` | {'int': 2833} |
| `shmemKb` | {'int': 2833} |
| `systemdProcesses` | {'int': 2833} |
| `systemdPssKb` | {'int': 2833} |
| `tmpfsDevShmKb` | {'int': 2833} |
| `tmpfsOtherKb` | {'int': 2833} |
| `tmpfsRunKb` | {'int': 2833} |
| `tmpfsRunUserKb` | {'int': 2833} |
| `tmpfsTailnetKb` | {'int': 2833} |
| `tmpfsTotalUsedKb` | {'int': 2833} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2833} |
| `boundedLogPssKb` | {'int': 2833} |
| `boxNodeOtherPssKb` | {'int': 2833} |
| `boxSystemPssKb` | {'int': 2833} |
| `cookiePersistPssKb` | {'int': 2833} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2833} |
| `desktopOtherPssKb` | {'int': 2833} |
| `egressTunnelPssKb` | {'int': 2833} |
| `execDaemonPrimaryPssKb` | {'int': 2833} |
| `execDaemonWindowProcesses` | {'int': 2833} |
| `execDaemonWindowPssKb` | {'int': 2833} |
| `exitWatchPssKb` | {'int': 2833} |
| `kind` | {'str': 2833} |
| `memoryTuning` | {'bool': 2833} |
| `memoryWatchPssKb` | {'int': 2833} |
| `picomPssKb` | {'int': 2833} |
| `playwrightServerPssKb` | {'int': 2833} |
| `playwrightWorkerPssKb` | {'int': 2833} |
| `sandHostPssKb` | {'int': 2833} |
| `sessionSyncPssKb` | {'int': 2833} |
| `storeFusePssKb` | {'int': 2833} |
| `supervisorPssKb` | {'int': 2833} |
| `systemdJournaldPssKb` | {'int': 2833} |
| `systemdOtherPssKb` | {'int': 2833} |
| `trustAnchorsPssKb` | {'int': 2833} |
| `uaGovernorPssKb` | {'int': 2833} |
| `unrecognizedNodeProcesses` | {'int': 2833} |
| `unrecognizedNodePssKb` | {'int': 2833} |
| `unrecognizedOtherPssKb` | {'int': 2833} |
| `webBotAuthPssKb` | {'int': 2833} |
| `websockifyPssKb` | {'int': 2833} |
| `windowRouterPssKb` | {'int': 2833} |
| `x11vncPssKb` | {'int': 2833} |
| `xfcePanelPssKb` | {'int': 2833} |
| `xfwm4PssKb` | {'int': 2833} |
| `xvfbPssKb` | {'int': 2833} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 568} |
| `kind` | {'str': 568} |
| `source` | {'str': 568} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2833 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
