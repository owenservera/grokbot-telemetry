# sandbox_telemetry_parse — 2026-12-29 12:46:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1512677 lines=2155
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 976 |
| `process_role_sample` | 976 |
| `store_fuse_start` | 195 |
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
| `chromeBrowserPssKb` | {'int': 976} |
| `chromeGpuPssKb` | {'int': 976} |
| `chromeOtherPssKb` | {'int': 976} |
| `chromeProcesses` | {'int': 976} |
| `chromeProfiles` | {'int': 976} |
| `chromeRendererMaxPssKb` | {'int': 976} |
| `chromeRendererPssKb` | {'int': 976} |
| `chromeRenderers` | {'int': 976} |
| `chromeTabs` | {'int': 976} |
| `chromeTabsProbedProfiles` | {'int': 976} |
| `chromeUtilityPssKb` | {'int': 976} |
| `desktopPssKb` | {'int': 976} |
| `hostPssKb` | {'int': 976} |
| `initMode` | {'str': 976} |
| `kind` | {'str': 976} |
| `memAvailableKb` | {'int': 976} |
| `memTotalKb` | {'int': 976} |
| `memoryTuning` | {'bool': 976} |
| `otherPssKb` | {'int': 976} |
| `processes` | {'int': 976} |
| `pssFallbackProcesses` | {'int': 976} |
| `pssShmemKb` | {'int': 976} |
| `shmemKb` | {'int': 976} |
| `systemdProcesses` | {'int': 976} |
| `systemdPssKb` | {'int': 976} |
| `tmpfsDevShmKb` | {'int': 976} |
| `tmpfsOtherKb` | {'int': 976} |
| `tmpfsRunKb` | {'int': 976} |
| `tmpfsRunUserKb` | {'int': 976} |
| `tmpfsTailnetKb` | {'int': 976} |
| `tmpfsTotalUsedKb` | {'int': 976} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 976} |
| `boundedLogPssKb` | {'int': 976} |
| `boxNodeOtherPssKb` | {'int': 976} |
| `boxSystemPssKb` | {'int': 976} |
| `cookiePersistPssKb` | {'int': 976} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 976} |
| `desktopOtherPssKb` | {'int': 976} |
| `egressTunnelPssKb` | {'int': 976} |
| `execDaemonPrimaryPssKb` | {'int': 976} |
| `execDaemonWindowProcesses` | {'int': 976} |
| `execDaemonWindowPssKb` | {'int': 976} |
| `exitWatchPssKb` | {'int': 976} |
| `kind` | {'str': 976} |
| `memoryTuning` | {'bool': 976} |
| `memoryWatchPssKb` | {'int': 976} |
| `picomPssKb` | {'int': 976} |
| `playwrightServerPssKb` | {'int': 976} |
| `playwrightWorkerPssKb` | {'int': 976} |
| `sandHostPssKb` | {'int': 976} |
| `sessionSyncPssKb` | {'int': 976} |
| `storeFusePssKb` | {'int': 976} |
| `supervisorPssKb` | {'int': 976} |
| `systemdJournaldPssKb` | {'int': 976} |
| `systemdOtherPssKb` | {'int': 976} |
| `trustAnchorsPssKb` | {'int': 976} |
| `uaGovernorPssKb` | {'int': 976} |
| `unrecognizedNodeProcesses` | {'int': 976} |
| `unrecognizedNodePssKb` | {'int': 976} |
| `unrecognizedOtherPssKb` | {'int': 976} |
| `webBotAuthPssKb` | {'int': 976} |
| `websockifyPssKb` | {'int': 976} |
| `windowRouterPssKb` | {'int': 976} |
| `x11vncPssKb` | {'int': 976} |
| `xfcePanelPssKb` | {'int': 976} |
| `xfwm4PssKb` | {'int': 976} |
| `xvfbPssKb` | {'int': 976} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 195} |
| `kind` | {'str': 195} |
| `source` | {'str': 195} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=976 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
