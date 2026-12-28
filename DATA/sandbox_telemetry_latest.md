# sandbox_telemetry_parse — 2026-12-28 19:58:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=377378 lines=547
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 243 |
| `process_role_sample` | 243 |
| `store_fuse_start` | 53 |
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
| `chromeBrowserPssKb` | {'int': 243} |
| `chromeGpuPssKb` | {'int': 243} |
| `chromeOtherPssKb` | {'int': 243} |
| `chromeProcesses` | {'int': 243} |
| `chromeProfiles` | {'int': 243} |
| `chromeRendererMaxPssKb` | {'int': 243} |
| `chromeRendererPssKb` | {'int': 243} |
| `chromeRenderers` | {'int': 243} |
| `chromeTabs` | {'int': 243} |
| `chromeTabsProbedProfiles` | {'int': 243} |
| `chromeUtilityPssKb` | {'int': 243} |
| `desktopPssKb` | {'int': 243} |
| `hostPssKb` | {'int': 243} |
| `initMode` | {'str': 243} |
| `kind` | {'str': 243} |
| `memAvailableKb` | {'int': 243} |
| `memTotalKb` | {'int': 243} |
| `memoryTuning` | {'bool': 243} |
| `otherPssKb` | {'int': 243} |
| `processes` | {'int': 243} |
| `pssFallbackProcesses` | {'int': 243} |
| `pssShmemKb` | {'int': 243} |
| `shmemKb` | {'int': 243} |
| `systemdProcesses` | {'int': 243} |
| `systemdPssKb` | {'int': 243} |
| `tmpfsDevShmKb` | {'int': 243} |
| `tmpfsOtherKb` | {'int': 243} |
| `tmpfsRunKb` | {'int': 243} |
| `tmpfsRunUserKb` | {'int': 243} |
| `tmpfsTailnetKb` | {'int': 243} |
| `tmpfsTotalUsedKb` | {'int': 243} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 243} |
| `boundedLogPssKb` | {'int': 243} |
| `boxNodeOtherPssKb` | {'int': 243} |
| `boxSystemPssKb` | {'int': 243} |
| `cookiePersistPssKb` | {'int': 243} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 243} |
| `desktopOtherPssKb` | {'int': 243} |
| `egressTunnelPssKb` | {'int': 243} |
| `execDaemonPrimaryPssKb` | {'int': 243} |
| `execDaemonWindowProcesses` | {'int': 243} |
| `execDaemonWindowPssKb` | {'int': 243} |
| `exitWatchPssKb` | {'int': 243} |
| `kind` | {'str': 243} |
| `memoryTuning` | {'bool': 243} |
| `memoryWatchPssKb` | {'int': 243} |
| `picomPssKb` | {'int': 243} |
| `playwrightServerPssKb` | {'int': 243} |
| `playwrightWorkerPssKb` | {'int': 243} |
| `sandHostPssKb` | {'int': 243} |
| `sessionSyncPssKb` | {'int': 243} |
| `storeFusePssKb` | {'int': 243} |
| `supervisorPssKb` | {'int': 243} |
| `systemdJournaldPssKb` | {'int': 243} |
| `systemdOtherPssKb` | {'int': 243} |
| `trustAnchorsPssKb` | {'int': 243} |
| `uaGovernorPssKb` | {'int': 243} |
| `unrecognizedNodeProcesses` | {'int': 243} |
| `unrecognizedNodePssKb` | {'int': 243} |
| `unrecognizedOtherPssKb` | {'int': 243} |
| `webBotAuthPssKb` | {'int': 243} |
| `websockifyPssKb` | {'int': 243} |
| `windowRouterPssKb` | {'int': 243} |
| `x11vncPssKb` | {'int': 243} |
| `xfcePanelPssKb` | {'int': 243} |
| `xfwm4PssKb` | {'int': 243} |
| `xvfbPssKb` | {'int': 243} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 53} |
| `kind` | {'str': 53} |
| `source` | {'str': 53} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=243 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
