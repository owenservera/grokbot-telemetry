# sandbox_telemetry_parse — 2026-12-29 09:36:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1303335 lines=1854
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 841 |
| `process_role_sample` | 841 |
| `store_fuse_start` | 164 |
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
| `chromeBrowserPssKb` | {'int': 841} |
| `chromeGpuPssKb` | {'int': 841} |
| `chromeOtherPssKb` | {'int': 841} |
| `chromeProcesses` | {'int': 841} |
| `chromeProfiles` | {'int': 841} |
| `chromeRendererMaxPssKb` | {'int': 841} |
| `chromeRendererPssKb` | {'int': 841} |
| `chromeRenderers` | {'int': 841} |
| `chromeTabs` | {'int': 841} |
| `chromeTabsProbedProfiles` | {'int': 841} |
| `chromeUtilityPssKb` | {'int': 841} |
| `desktopPssKb` | {'int': 841} |
| `hostPssKb` | {'int': 841} |
| `initMode` | {'str': 841} |
| `kind` | {'str': 841} |
| `memAvailableKb` | {'int': 841} |
| `memTotalKb` | {'int': 841} |
| `memoryTuning` | {'bool': 841} |
| `otherPssKb` | {'int': 841} |
| `processes` | {'int': 841} |
| `pssFallbackProcesses` | {'int': 841} |
| `pssShmemKb` | {'int': 841} |
| `shmemKb` | {'int': 841} |
| `systemdProcesses` | {'int': 841} |
| `systemdPssKb` | {'int': 841} |
| `tmpfsDevShmKb` | {'int': 841} |
| `tmpfsOtherKb` | {'int': 841} |
| `tmpfsRunKb` | {'int': 841} |
| `tmpfsRunUserKb` | {'int': 841} |
| `tmpfsTailnetKb` | {'int': 841} |
| `tmpfsTotalUsedKb` | {'int': 841} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 841} |
| `boundedLogPssKb` | {'int': 841} |
| `boxNodeOtherPssKb` | {'int': 841} |
| `boxSystemPssKb` | {'int': 841} |
| `cookiePersistPssKb` | {'int': 841} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 841} |
| `desktopOtherPssKb` | {'int': 841} |
| `egressTunnelPssKb` | {'int': 841} |
| `execDaemonPrimaryPssKb` | {'int': 841} |
| `execDaemonWindowProcesses` | {'int': 841} |
| `execDaemonWindowPssKb` | {'int': 841} |
| `exitWatchPssKb` | {'int': 841} |
| `kind` | {'str': 841} |
| `memoryTuning` | {'bool': 841} |
| `memoryWatchPssKb` | {'int': 841} |
| `picomPssKb` | {'int': 841} |
| `playwrightServerPssKb` | {'int': 841} |
| `playwrightWorkerPssKb` | {'int': 841} |
| `sandHostPssKb` | {'int': 841} |
| `sessionSyncPssKb` | {'int': 841} |
| `storeFusePssKb` | {'int': 841} |
| `supervisorPssKb` | {'int': 841} |
| `systemdJournaldPssKb` | {'int': 841} |
| `systemdOtherPssKb` | {'int': 841} |
| `trustAnchorsPssKb` | {'int': 841} |
| `uaGovernorPssKb` | {'int': 841} |
| `unrecognizedNodeProcesses` | {'int': 841} |
| `unrecognizedNodePssKb` | {'int': 841} |
| `unrecognizedOtherPssKb` | {'int': 841} |
| `webBotAuthPssKb` | {'int': 841} |
| `websockifyPssKb` | {'int': 841} |
| `windowRouterPssKb` | {'int': 841} |
| `x11vncPssKb` | {'int': 841} |
| `xfcePanelPssKb` | {'int': 841} |
| `xfwm4PssKb` | {'int': 841} |
| `xvfbPssKb` | {'int': 841} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 164} |
| `kind` | {'str': 164} |
| `source` | {'str': 164} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=841 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
