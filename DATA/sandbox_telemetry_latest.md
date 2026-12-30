# sandbox_telemetry_parse — 2026-12-30 10:53:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2986609 lines=4239
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1928 |
| `process_role_sample` | 1928 |
| `store_fuse_start` | 375 |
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
| `chromeBrowserPssKb` | {'int': 1928} |
| `chromeGpuPssKb` | {'int': 1928} |
| `chromeOtherPssKb` | {'int': 1928} |
| `chromeProcesses` | {'int': 1928} |
| `chromeProfiles` | {'int': 1928} |
| `chromeRendererMaxPssKb` | {'int': 1928} |
| `chromeRendererPssKb` | {'int': 1928} |
| `chromeRenderers` | {'int': 1928} |
| `chromeTabs` | {'int': 1928} |
| `chromeTabsProbedProfiles` | {'int': 1928} |
| `chromeUtilityPssKb` | {'int': 1928} |
| `desktopPssKb` | {'int': 1928} |
| `hostPssKb` | {'int': 1928} |
| `initMode` | {'str': 1928} |
| `kind` | {'str': 1928} |
| `memAvailableKb` | {'int': 1928} |
| `memTotalKb` | {'int': 1928} |
| `memoryTuning` | {'bool': 1928} |
| `otherPssKb` | {'int': 1928} |
| `processes` | {'int': 1928} |
| `pssFallbackProcesses` | {'int': 1928} |
| `pssShmemKb` | {'int': 1928} |
| `shmemKb` | {'int': 1928} |
| `systemdProcesses` | {'int': 1928} |
| `systemdPssKb` | {'int': 1928} |
| `tmpfsDevShmKb` | {'int': 1928} |
| `tmpfsOtherKb` | {'int': 1928} |
| `tmpfsRunKb` | {'int': 1928} |
| `tmpfsRunUserKb` | {'int': 1928} |
| `tmpfsTailnetKb` | {'int': 1928} |
| `tmpfsTotalUsedKb` | {'int': 1928} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1928} |
| `boundedLogPssKb` | {'int': 1928} |
| `boxNodeOtherPssKb` | {'int': 1928} |
| `boxSystemPssKb` | {'int': 1928} |
| `cookiePersistPssKb` | {'int': 1928} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1928} |
| `desktopOtherPssKb` | {'int': 1928} |
| `egressTunnelPssKb` | {'int': 1928} |
| `execDaemonPrimaryPssKb` | {'int': 1928} |
| `execDaemonWindowProcesses` | {'int': 1928} |
| `execDaemonWindowPssKb` | {'int': 1928} |
| `exitWatchPssKb` | {'int': 1928} |
| `kind` | {'str': 1928} |
| `memoryTuning` | {'bool': 1928} |
| `memoryWatchPssKb` | {'int': 1928} |
| `picomPssKb` | {'int': 1928} |
| `playwrightServerPssKb` | {'int': 1928} |
| `playwrightWorkerPssKb` | {'int': 1928} |
| `sandHostPssKb` | {'int': 1928} |
| `sessionSyncPssKb` | {'int': 1928} |
| `storeFusePssKb` | {'int': 1928} |
| `supervisorPssKb` | {'int': 1928} |
| `systemdJournaldPssKb` | {'int': 1928} |
| `systemdOtherPssKb` | {'int': 1928} |
| `trustAnchorsPssKb` | {'int': 1928} |
| `uaGovernorPssKb` | {'int': 1928} |
| `unrecognizedNodeProcesses` | {'int': 1928} |
| `unrecognizedNodePssKb` | {'int': 1928} |
| `unrecognizedOtherPssKb` | {'int': 1928} |
| `webBotAuthPssKb` | {'int': 1928} |
| `websockifyPssKb` | {'int': 1928} |
| `windowRouterPssKb` | {'int': 1928} |
| `x11vncPssKb` | {'int': 1928} |
| `xfcePanelPssKb` | {'int': 1928} |
| `xfwm4PssKb` | {'int': 1928} |
| `xvfbPssKb` | {'int': 1928} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 375} |
| `kind` | {'str': 375} |
| `source` | {'str': 375} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1928 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
