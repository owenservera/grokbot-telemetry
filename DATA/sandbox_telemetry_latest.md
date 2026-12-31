# sandbox_telemetry_parse — 2026-12-31 16:14:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4898585 lines=6975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3161 |
| `process_role_sample` | 3161 |
| `store_fuse_start` | 641 |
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
| `chromeBrowserPssKb` | {'int': 3161} |
| `chromeGpuPssKb` | {'int': 3161} |
| `chromeOtherPssKb` | {'int': 3161} |
| `chromeProcesses` | {'int': 3161} |
| `chromeProfiles` | {'int': 3161} |
| `chromeRendererMaxPssKb` | {'int': 3161} |
| `chromeRendererPssKb` | {'int': 3161} |
| `chromeRenderers` | {'int': 3161} |
| `chromeTabs` | {'int': 3161} |
| `chromeTabsProbedProfiles` | {'int': 3161} |
| `chromeUtilityPssKb` | {'int': 3161} |
| `desktopPssKb` | {'int': 3161} |
| `hostPssKb` | {'int': 3161} |
| `initMode` | {'str': 3161} |
| `kind` | {'str': 3161} |
| `memAvailableKb` | {'int': 3161} |
| `memTotalKb` | {'int': 3161} |
| `memoryTuning` | {'bool': 3161} |
| `otherPssKb` | {'int': 3161} |
| `processes` | {'int': 3161} |
| `pssFallbackProcesses` | {'int': 3161} |
| `pssShmemKb` | {'int': 3161} |
| `shmemKb` | {'int': 3161} |
| `systemdProcesses` | {'int': 3161} |
| `systemdPssKb` | {'int': 3161} |
| `tmpfsDevShmKb` | {'int': 3161} |
| `tmpfsOtherKb` | {'int': 3161} |
| `tmpfsRunKb` | {'int': 3161} |
| `tmpfsRunUserKb` | {'int': 3161} |
| `tmpfsTailnetKb` | {'int': 3161} |
| `tmpfsTotalUsedKb` | {'int': 3161} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3161} |
| `boundedLogPssKb` | {'int': 3161} |
| `boxNodeOtherPssKb` | {'int': 3161} |
| `boxSystemPssKb` | {'int': 3161} |
| `cookiePersistPssKb` | {'int': 3161} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3161} |
| `desktopOtherPssKb` | {'int': 3161} |
| `egressTunnelPssKb` | {'int': 3161} |
| `execDaemonPrimaryPssKb` | {'int': 3161} |
| `execDaemonWindowProcesses` | {'int': 3161} |
| `execDaemonWindowPssKb` | {'int': 3161} |
| `exitWatchPssKb` | {'int': 3161} |
| `kind` | {'str': 3161} |
| `memoryTuning` | {'bool': 3161} |
| `memoryWatchPssKb` | {'int': 3161} |
| `picomPssKb` | {'int': 3161} |
| `playwrightServerPssKb` | {'int': 3161} |
| `playwrightWorkerPssKb` | {'int': 3161} |
| `sandHostPssKb` | {'int': 3161} |
| `sessionSyncPssKb` | {'int': 3161} |
| `storeFusePssKb` | {'int': 3161} |
| `supervisorPssKb` | {'int': 3161} |
| `systemdJournaldPssKb` | {'int': 3161} |
| `systemdOtherPssKb` | {'int': 3161} |
| `trustAnchorsPssKb` | {'int': 3161} |
| `uaGovernorPssKb` | {'int': 3161} |
| `unrecognizedNodeProcesses` | {'int': 3161} |
| `unrecognizedNodePssKb` | {'int': 3161} |
| `unrecognizedOtherPssKb` | {'int': 3161} |
| `webBotAuthPssKb` | {'int': 3161} |
| `websockifyPssKb` | {'int': 3161} |
| `windowRouterPssKb` | {'int': 3161} |
| `x11vncPssKb` | {'int': 3161} |
| `xfcePanelPssKb` | {'int': 3161} |
| `xfwm4PssKb` | {'int': 3161} |
| `xvfbPssKb` | {'int': 3161} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 641} |
| `kind` | {'str': 641} |
| `source` | {'str': 641} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3161 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
