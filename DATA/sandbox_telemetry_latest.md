# sandbox_telemetry_parse — 2026-12-31 04:26:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4123603 lines=5870
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2661 |
| `process_role_sample` | 2661 |
| `store_fuse_start` | 536 |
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
| `chromeBrowserPssKb` | {'int': 2661} |
| `chromeGpuPssKb` | {'int': 2661} |
| `chromeOtherPssKb` | {'int': 2661} |
| `chromeProcesses` | {'int': 2661} |
| `chromeProfiles` | {'int': 2661} |
| `chromeRendererMaxPssKb` | {'int': 2661} |
| `chromeRendererPssKb` | {'int': 2661} |
| `chromeRenderers` | {'int': 2661} |
| `chromeTabs` | {'int': 2661} |
| `chromeTabsProbedProfiles` | {'int': 2661} |
| `chromeUtilityPssKb` | {'int': 2661} |
| `desktopPssKb` | {'int': 2661} |
| `hostPssKb` | {'int': 2661} |
| `initMode` | {'str': 2661} |
| `kind` | {'str': 2661} |
| `memAvailableKb` | {'int': 2661} |
| `memTotalKb` | {'int': 2661} |
| `memoryTuning` | {'bool': 2661} |
| `otherPssKb` | {'int': 2661} |
| `processes` | {'int': 2661} |
| `pssFallbackProcesses` | {'int': 2661} |
| `pssShmemKb` | {'int': 2661} |
| `shmemKb` | {'int': 2661} |
| `systemdProcesses` | {'int': 2661} |
| `systemdPssKb` | {'int': 2661} |
| `tmpfsDevShmKb` | {'int': 2661} |
| `tmpfsOtherKb` | {'int': 2661} |
| `tmpfsRunKb` | {'int': 2661} |
| `tmpfsRunUserKb` | {'int': 2661} |
| `tmpfsTailnetKb` | {'int': 2661} |
| `tmpfsTotalUsedKb` | {'int': 2661} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2661} |
| `boundedLogPssKb` | {'int': 2661} |
| `boxNodeOtherPssKb` | {'int': 2661} |
| `boxSystemPssKb` | {'int': 2661} |
| `cookiePersistPssKb` | {'int': 2661} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2661} |
| `desktopOtherPssKb` | {'int': 2661} |
| `egressTunnelPssKb` | {'int': 2661} |
| `execDaemonPrimaryPssKb` | {'int': 2661} |
| `execDaemonWindowProcesses` | {'int': 2661} |
| `execDaemonWindowPssKb` | {'int': 2661} |
| `exitWatchPssKb` | {'int': 2661} |
| `kind` | {'str': 2661} |
| `memoryTuning` | {'bool': 2661} |
| `memoryWatchPssKb` | {'int': 2661} |
| `picomPssKb` | {'int': 2661} |
| `playwrightServerPssKb` | {'int': 2661} |
| `playwrightWorkerPssKb` | {'int': 2661} |
| `sandHostPssKb` | {'int': 2661} |
| `sessionSyncPssKb` | {'int': 2661} |
| `storeFusePssKb` | {'int': 2661} |
| `supervisorPssKb` | {'int': 2661} |
| `systemdJournaldPssKb` | {'int': 2661} |
| `systemdOtherPssKb` | {'int': 2661} |
| `trustAnchorsPssKb` | {'int': 2661} |
| `uaGovernorPssKb` | {'int': 2661} |
| `unrecognizedNodeProcesses` | {'int': 2661} |
| `unrecognizedNodePssKb` | {'int': 2661} |
| `unrecognizedOtherPssKb` | {'int': 2661} |
| `webBotAuthPssKb` | {'int': 2661} |
| `websockifyPssKb` | {'int': 2661} |
| `windowRouterPssKb` | {'int': 2661} |
| `x11vncPssKb` | {'int': 2661} |
| `xfcePanelPssKb` | {'int': 2661} |
| `xfwm4PssKb` | {'int': 2661} |
| `xvfbPssKb` | {'int': 2661} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 536} |
| `kind` | {'str': 536} |
| `source` | {'str': 536} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2661 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
