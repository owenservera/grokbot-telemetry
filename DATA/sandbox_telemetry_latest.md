# sandbox_telemetry_parse — 2026-12-30 20:44:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3628521 lines=5156
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2342 |
| `process_role_sample` | 2342 |
| `store_fuse_start` | 462 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 2342} |
| `chromeGpuPssKb` | {'int': 2342} |
| `chromeOtherPssKb` | {'int': 2342} |
| `chromeProcesses` | {'int': 2342} |
| `chromeProfiles` | {'int': 2342} |
| `chromeRendererMaxPssKb` | {'int': 2342} |
| `chromeRendererPssKb` | {'int': 2342} |
| `chromeRenderers` | {'int': 2342} |
| `chromeTabs` | {'int': 2342} |
| `chromeTabsProbedProfiles` | {'int': 2342} |
| `chromeUtilityPssKb` | {'int': 2342} |
| `desktopPssKb` | {'int': 2342} |
| `hostPssKb` | {'int': 2342} |
| `initMode` | {'str': 2342} |
| `kind` | {'str': 2342} |
| `memAvailableKb` | {'int': 2342} |
| `memTotalKb` | {'int': 2342} |
| `memoryTuning` | {'bool': 2342} |
| `otherPssKb` | {'int': 2342} |
| `processes` | {'int': 2342} |
| `pssFallbackProcesses` | {'int': 2342} |
| `pssShmemKb` | {'int': 2342} |
| `shmemKb` | {'int': 2342} |
| `systemdProcesses` | {'int': 2342} |
| `systemdPssKb` | {'int': 2342} |
| `tmpfsDevShmKb` | {'int': 2342} |
| `tmpfsOtherKb` | {'int': 2342} |
| `tmpfsRunKb` | {'int': 2342} |
| `tmpfsRunUserKb` | {'int': 2342} |
| `tmpfsTailnetKb` | {'int': 2342} |
| `tmpfsTotalUsedKb` | {'int': 2342} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2342} |
| `boundedLogPssKb` | {'int': 2342} |
| `boxNodeOtherPssKb` | {'int': 2342} |
| `boxSystemPssKb` | {'int': 2342} |
| `cookiePersistPssKb` | {'int': 2342} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2342} |
| `desktopOtherPssKb` | {'int': 2342} |
| `egressTunnelPssKb` | {'int': 2342} |
| `execDaemonPrimaryPssKb` | {'int': 2342} |
| `execDaemonWindowProcesses` | {'int': 2342} |
| `execDaemonWindowPssKb` | {'int': 2342} |
| `exitWatchPssKb` | {'int': 2342} |
| `kind` | {'str': 2342} |
| `memoryTuning` | {'bool': 2342} |
| `memoryWatchPssKb` | {'int': 2342} |
| `picomPssKb` | {'int': 2342} |
| `playwrightServerPssKb` | {'int': 2342} |
| `playwrightWorkerPssKb` | {'int': 2342} |
| `sandHostPssKb` | {'int': 2342} |
| `sessionSyncPssKb` | {'int': 2342} |
| `storeFusePssKb` | {'int': 2342} |
| `supervisorPssKb` | {'int': 2342} |
| `systemdJournaldPssKb` | {'int': 2342} |
| `systemdOtherPssKb` | {'int': 2342} |
| `trustAnchorsPssKb` | {'int': 2342} |
| `uaGovernorPssKb` | {'int': 2342} |
| `unrecognizedNodeProcesses` | {'int': 2342} |
| `unrecognizedNodePssKb` | {'int': 2342} |
| `unrecognizedOtherPssKb` | {'int': 2342} |
| `webBotAuthPssKb` | {'int': 2342} |
| `websockifyPssKb` | {'int': 2342} |
| `windowRouterPssKb` | {'int': 2342} |
| `x11vncPssKb` | {'int': 2342} |
| `xfcePanelPssKb` | {'int': 2342} |
| `xfwm4PssKb` | {'int': 2342} |
| `xvfbPssKb` | {'int': 2342} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 462} |
| `kind` | {'str': 462} |
| `source` | {'str': 462} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2342 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
