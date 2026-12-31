# sandbox_telemetry_parse — 2026-12-31 22:50:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5304154 lines=7566
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3422 |
| `process_role_sample` | 3422 |
| `store_fuse_start` | 710 |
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
| `chromeBrowserPssKb` | {'int': 3422} |
| `chromeGpuPssKb` | {'int': 3422} |
| `chromeOtherPssKb` | {'int': 3422} |
| `chromeProcesses` | {'int': 3422} |
| `chromeProfiles` | {'int': 3422} |
| `chromeRendererMaxPssKb` | {'int': 3422} |
| `chromeRendererPssKb` | {'int': 3422} |
| `chromeRenderers` | {'int': 3422} |
| `chromeTabs` | {'int': 3422} |
| `chromeTabsProbedProfiles` | {'int': 3422} |
| `chromeUtilityPssKb` | {'int': 3422} |
| `desktopPssKb` | {'int': 3422} |
| `hostPssKb` | {'int': 3422} |
| `initMode` | {'str': 3422} |
| `kind` | {'str': 3422} |
| `memAvailableKb` | {'int': 3422} |
| `memTotalKb` | {'int': 3422} |
| `memoryTuning` | {'bool': 3422} |
| `otherPssKb` | {'int': 3422} |
| `processes` | {'int': 3422} |
| `pssFallbackProcesses` | {'int': 3422} |
| `pssShmemKb` | {'int': 3422} |
| `shmemKb` | {'int': 3422} |
| `systemdProcesses` | {'int': 3422} |
| `systemdPssKb` | {'int': 3422} |
| `tmpfsDevShmKb` | {'int': 3422} |
| `tmpfsOtherKb` | {'int': 3422} |
| `tmpfsRunKb` | {'int': 3422} |
| `tmpfsRunUserKb` | {'int': 3422} |
| `tmpfsTailnetKb` | {'int': 3422} |
| `tmpfsTotalUsedKb` | {'int': 3422} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3422} |
| `boundedLogPssKb` | {'int': 3422} |
| `boxNodeOtherPssKb` | {'int': 3422} |
| `boxSystemPssKb` | {'int': 3422} |
| `cookiePersistPssKb` | {'int': 3422} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3422} |
| `desktopOtherPssKb` | {'int': 3422} |
| `egressTunnelPssKb` | {'int': 3422} |
| `execDaemonPrimaryPssKb` | {'int': 3422} |
| `execDaemonWindowProcesses` | {'int': 3422} |
| `execDaemonWindowPssKb` | {'int': 3422} |
| `exitWatchPssKb` | {'int': 3422} |
| `kind` | {'str': 3422} |
| `memoryTuning` | {'bool': 3422} |
| `memoryWatchPssKb` | {'int': 3422} |
| `picomPssKb` | {'int': 3422} |
| `playwrightServerPssKb` | {'int': 3422} |
| `playwrightWorkerPssKb` | {'int': 3422} |
| `sandHostPssKb` | {'int': 3422} |
| `sessionSyncPssKb` | {'int': 3422} |
| `storeFusePssKb` | {'int': 3422} |
| `supervisorPssKb` | {'int': 3422} |
| `systemdJournaldPssKb` | {'int': 3422} |
| `systemdOtherPssKb` | {'int': 3422} |
| `trustAnchorsPssKb` | {'int': 3422} |
| `uaGovernorPssKb` | {'int': 3422} |
| `unrecognizedNodeProcesses` | {'int': 3422} |
| `unrecognizedNodePssKb` | {'int': 3422} |
| `unrecognizedOtherPssKb` | {'int': 3422} |
| `webBotAuthPssKb` | {'int': 3422} |
| `websockifyPssKb` | {'int': 3422} |
| `windowRouterPssKb` | {'int': 3422} |
| `x11vncPssKb` | {'int': 3422} |
| `xfcePanelPssKb` | {'int': 3422} |
| `xfwm4PssKb` | {'int': 3422} |
| `xvfbPssKb` | {'int': 3422} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 710} |
| `kind` | {'str': 710} |
| `source` | {'str': 710} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3422 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
