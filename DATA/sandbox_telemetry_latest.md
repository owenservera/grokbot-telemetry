# sandbox_telemetry_parse — 2026-12-29 01:09:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=741402 lines=1061
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 478 |
| `process_role_sample` | 478 |
| `store_fuse_start` | 97 |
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
| `chromeBrowserPssKb` | {'int': 478} |
| `chromeGpuPssKb` | {'int': 478} |
| `chromeOtherPssKb` | {'int': 478} |
| `chromeProcesses` | {'int': 478} |
| `chromeProfiles` | {'int': 478} |
| `chromeRendererMaxPssKb` | {'int': 478} |
| `chromeRendererPssKb` | {'int': 478} |
| `chromeRenderers` | {'int': 478} |
| `chromeTabs` | {'int': 478} |
| `chromeTabsProbedProfiles` | {'int': 478} |
| `chromeUtilityPssKb` | {'int': 478} |
| `desktopPssKb` | {'int': 478} |
| `hostPssKb` | {'int': 478} |
| `initMode` | {'str': 478} |
| `kind` | {'str': 478} |
| `memAvailableKb` | {'int': 478} |
| `memTotalKb` | {'int': 478} |
| `memoryTuning` | {'bool': 478} |
| `otherPssKb` | {'int': 478} |
| `processes` | {'int': 478} |
| `pssFallbackProcesses` | {'int': 478} |
| `pssShmemKb` | {'int': 478} |
| `shmemKb` | {'int': 478} |
| `systemdProcesses` | {'int': 478} |
| `systemdPssKb` | {'int': 478} |
| `tmpfsDevShmKb` | {'int': 478} |
| `tmpfsOtherKb` | {'int': 478} |
| `tmpfsRunKb` | {'int': 478} |
| `tmpfsRunUserKb` | {'int': 478} |
| `tmpfsTailnetKb` | {'int': 478} |
| `tmpfsTotalUsedKb` | {'int': 478} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 478} |
| `boundedLogPssKb` | {'int': 478} |
| `boxNodeOtherPssKb` | {'int': 478} |
| `boxSystemPssKb` | {'int': 478} |
| `cookiePersistPssKb` | {'int': 478} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 478} |
| `desktopOtherPssKb` | {'int': 478} |
| `egressTunnelPssKb` | {'int': 478} |
| `execDaemonPrimaryPssKb` | {'int': 478} |
| `execDaemonWindowProcesses` | {'int': 478} |
| `execDaemonWindowPssKb` | {'int': 478} |
| `exitWatchPssKb` | {'int': 478} |
| `kind` | {'str': 478} |
| `memoryTuning` | {'bool': 478} |
| `memoryWatchPssKb` | {'int': 478} |
| `picomPssKb` | {'int': 478} |
| `playwrightServerPssKb` | {'int': 478} |
| `playwrightWorkerPssKb` | {'int': 478} |
| `sandHostPssKb` | {'int': 478} |
| `sessionSyncPssKb` | {'int': 478} |
| `storeFusePssKb` | {'int': 478} |
| `supervisorPssKb` | {'int': 478} |
| `systemdJournaldPssKb` | {'int': 478} |
| `systemdOtherPssKb` | {'int': 478} |
| `trustAnchorsPssKb` | {'int': 478} |
| `uaGovernorPssKb` | {'int': 478} |
| `unrecognizedNodeProcesses` | {'int': 478} |
| `unrecognizedNodePssKb` | {'int': 478} |
| `unrecognizedOtherPssKb` | {'int': 478} |
| `webBotAuthPssKb` | {'int': 478} |
| `websockifyPssKb` | {'int': 478} |
| `windowRouterPssKb` | {'int': 478} |
| `x11vncPssKb` | {'int': 478} |
| `xfcePanelPssKb` | {'int': 478} |
| `xfwm4PssKb` | {'int': 478} |
| `xvfbPssKb` | {'int': 478} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 97} |
| `kind` | {'str': 97} |
| `source` | {'str': 97} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=478 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
