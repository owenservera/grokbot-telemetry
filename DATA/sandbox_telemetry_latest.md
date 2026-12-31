# sandbox_telemetry_parse — 2026-12-31 13:58:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4745118 lines=6755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3062 |
| `process_role_sample` | 3062 |
| `store_fuse_start` | 619 |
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
| `chromeBrowserPssKb` | {'int': 3062} |
| `chromeGpuPssKb` | {'int': 3062} |
| `chromeOtherPssKb` | {'int': 3062} |
| `chromeProcesses` | {'int': 3062} |
| `chromeProfiles` | {'int': 3062} |
| `chromeRendererMaxPssKb` | {'int': 3062} |
| `chromeRendererPssKb` | {'int': 3062} |
| `chromeRenderers` | {'int': 3062} |
| `chromeTabs` | {'int': 3062} |
| `chromeTabsProbedProfiles` | {'int': 3062} |
| `chromeUtilityPssKb` | {'int': 3062} |
| `desktopPssKb` | {'int': 3062} |
| `hostPssKb` | {'int': 3062} |
| `initMode` | {'str': 3062} |
| `kind` | {'str': 3062} |
| `memAvailableKb` | {'int': 3062} |
| `memTotalKb` | {'int': 3062} |
| `memoryTuning` | {'bool': 3062} |
| `otherPssKb` | {'int': 3062} |
| `processes` | {'int': 3062} |
| `pssFallbackProcesses` | {'int': 3062} |
| `pssShmemKb` | {'int': 3062} |
| `shmemKb` | {'int': 3062} |
| `systemdProcesses` | {'int': 3062} |
| `systemdPssKb` | {'int': 3062} |
| `tmpfsDevShmKb` | {'int': 3062} |
| `tmpfsOtherKb` | {'int': 3062} |
| `tmpfsRunKb` | {'int': 3062} |
| `tmpfsRunUserKb` | {'int': 3062} |
| `tmpfsTailnetKb` | {'int': 3062} |
| `tmpfsTotalUsedKb` | {'int': 3062} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3062} |
| `boundedLogPssKb` | {'int': 3062} |
| `boxNodeOtherPssKb` | {'int': 3062} |
| `boxSystemPssKb` | {'int': 3062} |
| `cookiePersistPssKb` | {'int': 3062} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3062} |
| `desktopOtherPssKb` | {'int': 3062} |
| `egressTunnelPssKb` | {'int': 3062} |
| `execDaemonPrimaryPssKb` | {'int': 3062} |
| `execDaemonWindowProcesses` | {'int': 3062} |
| `execDaemonWindowPssKb` | {'int': 3062} |
| `exitWatchPssKb` | {'int': 3062} |
| `kind` | {'str': 3062} |
| `memoryTuning` | {'bool': 3062} |
| `memoryWatchPssKb` | {'int': 3062} |
| `picomPssKb` | {'int': 3062} |
| `playwrightServerPssKb` | {'int': 3062} |
| `playwrightWorkerPssKb` | {'int': 3062} |
| `sandHostPssKb` | {'int': 3062} |
| `sessionSyncPssKb` | {'int': 3062} |
| `storeFusePssKb` | {'int': 3062} |
| `supervisorPssKb` | {'int': 3062} |
| `systemdJournaldPssKb` | {'int': 3062} |
| `systemdOtherPssKb` | {'int': 3062} |
| `trustAnchorsPssKb` | {'int': 3062} |
| `uaGovernorPssKb` | {'int': 3062} |
| `unrecognizedNodeProcesses` | {'int': 3062} |
| `unrecognizedNodePssKb` | {'int': 3062} |
| `unrecognizedOtherPssKb` | {'int': 3062} |
| `webBotAuthPssKb` | {'int': 3062} |
| `websockifyPssKb` | {'int': 3062} |
| `windowRouterPssKb` | {'int': 3062} |
| `x11vncPssKb` | {'int': 3062} |
| `xfcePanelPssKb` | {'int': 3062} |
| `xfwm4PssKb` | {'int': 3062} |
| `xvfbPssKb` | {'int': 3062} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 619} |
| `kind` | {'str': 619} |
| `source` | {'str': 619} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3062 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
