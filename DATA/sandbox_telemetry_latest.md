# sandbox_telemetry_parse — 2026-12-31 11:48:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4611443 lines=6560
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2976 |
| `process_role_sample` | 2976 |
| `store_fuse_start` | 596 |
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
| `chromeBrowserPssKb` | {'int': 2976} |
| `chromeGpuPssKb` | {'int': 2976} |
| `chromeOtherPssKb` | {'int': 2976} |
| `chromeProcesses` | {'int': 2976} |
| `chromeProfiles` | {'int': 2976} |
| `chromeRendererMaxPssKb` | {'int': 2976} |
| `chromeRendererPssKb` | {'int': 2976} |
| `chromeRenderers` | {'int': 2976} |
| `chromeTabs` | {'int': 2976} |
| `chromeTabsProbedProfiles` | {'int': 2976} |
| `chromeUtilityPssKb` | {'int': 2976} |
| `desktopPssKb` | {'int': 2976} |
| `hostPssKb` | {'int': 2976} |
| `initMode` | {'str': 2976} |
| `kind` | {'str': 2976} |
| `memAvailableKb` | {'int': 2976} |
| `memTotalKb` | {'int': 2976} |
| `memoryTuning` | {'bool': 2976} |
| `otherPssKb` | {'int': 2976} |
| `processes` | {'int': 2976} |
| `pssFallbackProcesses` | {'int': 2976} |
| `pssShmemKb` | {'int': 2976} |
| `shmemKb` | {'int': 2976} |
| `systemdProcesses` | {'int': 2976} |
| `systemdPssKb` | {'int': 2976} |
| `tmpfsDevShmKb` | {'int': 2976} |
| `tmpfsOtherKb` | {'int': 2976} |
| `tmpfsRunKb` | {'int': 2976} |
| `tmpfsRunUserKb` | {'int': 2976} |
| `tmpfsTailnetKb` | {'int': 2976} |
| `tmpfsTotalUsedKb` | {'int': 2976} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2976} |
| `boundedLogPssKb` | {'int': 2976} |
| `boxNodeOtherPssKb` | {'int': 2976} |
| `boxSystemPssKb` | {'int': 2976} |
| `cookiePersistPssKb` | {'int': 2976} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2976} |
| `desktopOtherPssKb` | {'int': 2976} |
| `egressTunnelPssKb` | {'int': 2976} |
| `execDaemonPrimaryPssKb` | {'int': 2976} |
| `execDaemonWindowProcesses` | {'int': 2976} |
| `execDaemonWindowPssKb` | {'int': 2976} |
| `exitWatchPssKb` | {'int': 2976} |
| `kind` | {'str': 2976} |
| `memoryTuning` | {'bool': 2976} |
| `memoryWatchPssKb` | {'int': 2976} |
| `picomPssKb` | {'int': 2976} |
| `playwrightServerPssKb` | {'int': 2976} |
| `playwrightWorkerPssKb` | {'int': 2976} |
| `sandHostPssKb` | {'int': 2976} |
| `sessionSyncPssKb` | {'int': 2976} |
| `storeFusePssKb` | {'int': 2976} |
| `supervisorPssKb` | {'int': 2976} |
| `systemdJournaldPssKb` | {'int': 2976} |
| `systemdOtherPssKb` | {'int': 2976} |
| `trustAnchorsPssKb` | {'int': 2976} |
| `uaGovernorPssKb` | {'int': 2976} |
| `unrecognizedNodeProcesses` | {'int': 2976} |
| `unrecognizedNodePssKb` | {'int': 2976} |
| `unrecognizedOtherPssKb` | {'int': 2976} |
| `webBotAuthPssKb` | {'int': 2976} |
| `websockifyPssKb` | {'int': 2976} |
| `windowRouterPssKb` | {'int': 2976} |
| `x11vncPssKb` | {'int': 2976} |
| `xfcePanelPssKb` | {'int': 2976} |
| `xfwm4PssKb` | {'int': 2976} |
| `xvfbPssKb` | {'int': 2976} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 596} |
| `kind` | {'str': 596} |
| `source` | {'str': 596} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2976 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
