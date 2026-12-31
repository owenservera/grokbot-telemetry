# sandbox_telemetry_parse — 2026-12-31 17:51:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4996751 lines=7121
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3224 |
| `process_role_sample` | 3224 |
| `store_fuse_start` | 661 |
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
| `chromeBrowserPssKb` | {'int': 3224} |
| `chromeGpuPssKb` | {'int': 3224} |
| `chromeOtherPssKb` | {'int': 3224} |
| `chromeProcesses` | {'int': 3224} |
| `chromeProfiles` | {'int': 3224} |
| `chromeRendererMaxPssKb` | {'int': 3224} |
| `chromeRendererPssKb` | {'int': 3224} |
| `chromeRenderers` | {'int': 3224} |
| `chromeTabs` | {'int': 3224} |
| `chromeTabsProbedProfiles` | {'int': 3224} |
| `chromeUtilityPssKb` | {'int': 3224} |
| `desktopPssKb` | {'int': 3224} |
| `hostPssKb` | {'int': 3224} |
| `initMode` | {'str': 3224} |
| `kind` | {'str': 3224} |
| `memAvailableKb` | {'int': 3224} |
| `memTotalKb` | {'int': 3224} |
| `memoryTuning` | {'bool': 3224} |
| `otherPssKb` | {'int': 3224} |
| `processes` | {'int': 3224} |
| `pssFallbackProcesses` | {'int': 3224} |
| `pssShmemKb` | {'int': 3224} |
| `shmemKb` | {'int': 3224} |
| `systemdProcesses` | {'int': 3224} |
| `systemdPssKb` | {'int': 3224} |
| `tmpfsDevShmKb` | {'int': 3224} |
| `tmpfsOtherKb` | {'int': 3224} |
| `tmpfsRunKb` | {'int': 3224} |
| `tmpfsRunUserKb` | {'int': 3224} |
| `tmpfsTailnetKb` | {'int': 3224} |
| `tmpfsTotalUsedKb` | {'int': 3224} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3224} |
| `boundedLogPssKb` | {'int': 3224} |
| `boxNodeOtherPssKb` | {'int': 3224} |
| `boxSystemPssKb` | {'int': 3224} |
| `cookiePersistPssKb` | {'int': 3224} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3224} |
| `desktopOtherPssKb` | {'int': 3224} |
| `egressTunnelPssKb` | {'int': 3224} |
| `execDaemonPrimaryPssKb` | {'int': 3224} |
| `execDaemonWindowProcesses` | {'int': 3224} |
| `execDaemonWindowPssKb` | {'int': 3224} |
| `exitWatchPssKb` | {'int': 3224} |
| `kind` | {'str': 3224} |
| `memoryTuning` | {'bool': 3224} |
| `memoryWatchPssKb` | {'int': 3224} |
| `picomPssKb` | {'int': 3224} |
| `playwrightServerPssKb` | {'int': 3224} |
| `playwrightWorkerPssKb` | {'int': 3224} |
| `sandHostPssKb` | {'int': 3224} |
| `sessionSyncPssKb` | {'int': 3224} |
| `storeFusePssKb` | {'int': 3224} |
| `supervisorPssKb` | {'int': 3224} |
| `systemdJournaldPssKb` | {'int': 3224} |
| `systemdOtherPssKb` | {'int': 3224} |
| `trustAnchorsPssKb` | {'int': 3224} |
| `uaGovernorPssKb` | {'int': 3224} |
| `unrecognizedNodeProcesses` | {'int': 3224} |
| `unrecognizedNodePssKb` | {'int': 3224} |
| `unrecognizedOtherPssKb` | {'int': 3224} |
| `webBotAuthPssKb` | {'int': 3224} |
| `websockifyPssKb` | {'int': 3224} |
| `windowRouterPssKb` | {'int': 3224} |
| `x11vncPssKb` | {'int': 3224} |
| `xfcePanelPssKb` | {'int': 3224} |
| `xfwm4PssKb` | {'int': 3224} |
| `xvfbPssKb` | {'int': 3224} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 661} |
| `kind` | {'str': 661} |
| `source` | {'str': 661} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3224 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
