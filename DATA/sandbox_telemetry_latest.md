# sandbox_telemetry_parse — 2026-12-28 19:09:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=324678 lines=472
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 209 |
| `process_role_sample` | 209 |
| `store_fuse_start` | 46 |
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
| `chromeBrowserPssKb` | {'int': 209} |
| `chromeGpuPssKb` | {'int': 209} |
| `chromeOtherPssKb` | {'int': 209} |
| `chromeProcesses` | {'int': 209} |
| `chromeProfiles` | {'int': 209} |
| `chromeRendererMaxPssKb` | {'int': 209} |
| `chromeRendererPssKb` | {'int': 209} |
| `chromeRenderers` | {'int': 209} |
| `chromeTabs` | {'int': 209} |
| `chromeTabsProbedProfiles` | {'int': 209} |
| `chromeUtilityPssKb` | {'int': 209} |
| `desktopPssKb` | {'int': 209} |
| `hostPssKb` | {'int': 209} |
| `initMode` | {'str': 209} |
| `kind` | {'str': 209} |
| `memAvailableKb` | {'int': 209} |
| `memTotalKb` | {'int': 209} |
| `memoryTuning` | {'bool': 209} |
| `otherPssKb` | {'int': 209} |
| `processes` | {'int': 209} |
| `pssFallbackProcesses` | {'int': 209} |
| `pssShmemKb` | {'int': 209} |
| `shmemKb` | {'int': 209} |
| `systemdProcesses` | {'int': 209} |
| `systemdPssKb` | {'int': 209} |
| `tmpfsDevShmKb` | {'int': 209} |
| `tmpfsOtherKb` | {'int': 209} |
| `tmpfsRunKb` | {'int': 209} |
| `tmpfsRunUserKb` | {'int': 209} |
| `tmpfsTailnetKb` | {'int': 209} |
| `tmpfsTotalUsedKb` | {'int': 209} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 209} |
| `boundedLogPssKb` | {'int': 209} |
| `boxNodeOtherPssKb` | {'int': 209} |
| `boxSystemPssKb` | {'int': 209} |
| `cookiePersistPssKb` | {'int': 209} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 209} |
| `desktopOtherPssKb` | {'int': 209} |
| `egressTunnelPssKb` | {'int': 209} |
| `execDaemonPrimaryPssKb` | {'int': 209} |
| `execDaemonWindowProcesses` | {'int': 209} |
| `execDaemonWindowPssKb` | {'int': 209} |
| `exitWatchPssKb` | {'int': 209} |
| `kind` | {'str': 209} |
| `memoryTuning` | {'bool': 209} |
| `memoryWatchPssKb` | {'int': 209} |
| `picomPssKb` | {'int': 209} |
| `playwrightServerPssKb` | {'int': 209} |
| `playwrightWorkerPssKb` | {'int': 209} |
| `sandHostPssKb` | {'int': 209} |
| `sessionSyncPssKb` | {'int': 209} |
| `storeFusePssKb` | {'int': 209} |
| `supervisorPssKb` | {'int': 209} |
| `systemdJournaldPssKb` | {'int': 209} |
| `systemdOtherPssKb` | {'int': 209} |
| `trustAnchorsPssKb` | {'int': 209} |
| `uaGovernorPssKb` | {'int': 209} |
| `unrecognizedNodeProcesses` | {'int': 209} |
| `unrecognizedNodePssKb` | {'int': 209} |
| `unrecognizedOtherPssKb` | {'int': 209} |
| `webBotAuthPssKb` | {'int': 209} |
| `websockifyPssKb` | {'int': 209} |
| `windowRouterPssKb` | {'int': 209} |
| `x11vncPssKb` | {'int': 209} |
| `xfcePanelPssKb` | {'int': 209} |
| `xfwm4PssKb` | {'int': 209} |
| `xvfbPssKb` | {'int': 209} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 46} |
| `kind` | {'str': 46} |
| `source` | {'str': 46} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=209 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
