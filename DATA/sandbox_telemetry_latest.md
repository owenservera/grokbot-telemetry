# sandbox_telemetry_parse — 2026-12-29 09:04:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1260225 lines=1796
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 813 |
| `process_role_sample` | 813 |
| `store_fuse_start` | 162 |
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
| `chromeBrowserPssKb` | {'int': 813} |
| `chromeGpuPssKb` | {'int': 813} |
| `chromeOtherPssKb` | {'int': 813} |
| `chromeProcesses` | {'int': 813} |
| `chromeProfiles` | {'int': 813} |
| `chromeRendererMaxPssKb` | {'int': 813} |
| `chromeRendererPssKb` | {'int': 813} |
| `chromeRenderers` | {'int': 813} |
| `chromeTabs` | {'int': 813} |
| `chromeTabsProbedProfiles` | {'int': 813} |
| `chromeUtilityPssKb` | {'int': 813} |
| `desktopPssKb` | {'int': 813} |
| `hostPssKb` | {'int': 813} |
| `initMode` | {'str': 813} |
| `kind` | {'str': 813} |
| `memAvailableKb` | {'int': 813} |
| `memTotalKb` | {'int': 813} |
| `memoryTuning` | {'bool': 813} |
| `otherPssKb` | {'int': 813} |
| `processes` | {'int': 813} |
| `pssFallbackProcesses` | {'int': 813} |
| `pssShmemKb` | {'int': 813} |
| `shmemKb` | {'int': 813} |
| `systemdProcesses` | {'int': 813} |
| `systemdPssKb` | {'int': 813} |
| `tmpfsDevShmKb` | {'int': 813} |
| `tmpfsOtherKb` | {'int': 813} |
| `tmpfsRunKb` | {'int': 813} |
| `tmpfsRunUserKb` | {'int': 813} |
| `tmpfsTailnetKb` | {'int': 813} |
| `tmpfsTotalUsedKb` | {'int': 813} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 813} |
| `boundedLogPssKb` | {'int': 813} |
| `boxNodeOtherPssKb` | {'int': 813} |
| `boxSystemPssKb` | {'int': 813} |
| `cookiePersistPssKb` | {'int': 813} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 813} |
| `desktopOtherPssKb` | {'int': 813} |
| `egressTunnelPssKb` | {'int': 813} |
| `execDaemonPrimaryPssKb` | {'int': 813} |
| `execDaemonWindowProcesses` | {'int': 813} |
| `execDaemonWindowPssKb` | {'int': 813} |
| `exitWatchPssKb` | {'int': 813} |
| `kind` | {'str': 813} |
| `memoryTuning` | {'bool': 813} |
| `memoryWatchPssKb` | {'int': 813} |
| `picomPssKb` | {'int': 813} |
| `playwrightServerPssKb` | {'int': 813} |
| `playwrightWorkerPssKb` | {'int': 813} |
| `sandHostPssKb` | {'int': 813} |
| `sessionSyncPssKb` | {'int': 813} |
| `storeFusePssKb` | {'int': 813} |
| `supervisorPssKb` | {'int': 813} |
| `systemdJournaldPssKb` | {'int': 813} |
| `systemdOtherPssKb` | {'int': 813} |
| `trustAnchorsPssKb` | {'int': 813} |
| `uaGovernorPssKb` | {'int': 813} |
| `unrecognizedNodeProcesses` | {'int': 813} |
| `unrecognizedNodePssKb` | {'int': 813} |
| `unrecognizedOtherPssKb` | {'int': 813} |
| `webBotAuthPssKb` | {'int': 813} |
| `websockifyPssKb` | {'int': 813} |
| `windowRouterPssKb` | {'int': 813} |
| `x11vncPssKb` | {'int': 813} |
| `xfcePanelPssKb` | {'int': 813} |
| `xfwm4PssKb` | {'int': 813} |
| `xvfbPssKb` | {'int': 813} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 162} |
| `kind` | {'str': 162} |
| `source` | {'str': 162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=813 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
