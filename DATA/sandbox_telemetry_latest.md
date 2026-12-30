# sandbox_telemetry_parse — 2026-12-30 17:37:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3433080 lines=4876
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2216 |
| `process_role_sample` | 2216 |
| `store_fuse_start` | 436 |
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
| `chromeBrowserPssKb` | {'int': 2216} |
| `chromeGpuPssKb` | {'int': 2216} |
| `chromeOtherPssKb` | {'int': 2216} |
| `chromeProcesses` | {'int': 2216} |
| `chromeProfiles` | {'int': 2216} |
| `chromeRendererMaxPssKb` | {'int': 2216} |
| `chromeRendererPssKb` | {'int': 2216} |
| `chromeRenderers` | {'int': 2216} |
| `chromeTabs` | {'int': 2216} |
| `chromeTabsProbedProfiles` | {'int': 2216} |
| `chromeUtilityPssKb` | {'int': 2216} |
| `desktopPssKb` | {'int': 2216} |
| `hostPssKb` | {'int': 2216} |
| `initMode` | {'str': 2216} |
| `kind` | {'str': 2216} |
| `memAvailableKb` | {'int': 2216} |
| `memTotalKb` | {'int': 2216} |
| `memoryTuning` | {'bool': 2216} |
| `otherPssKb` | {'int': 2216} |
| `processes` | {'int': 2216} |
| `pssFallbackProcesses` | {'int': 2216} |
| `pssShmemKb` | {'int': 2216} |
| `shmemKb` | {'int': 2216} |
| `systemdProcesses` | {'int': 2216} |
| `systemdPssKb` | {'int': 2216} |
| `tmpfsDevShmKb` | {'int': 2216} |
| `tmpfsOtherKb` | {'int': 2216} |
| `tmpfsRunKb` | {'int': 2216} |
| `tmpfsRunUserKb` | {'int': 2216} |
| `tmpfsTailnetKb` | {'int': 2216} |
| `tmpfsTotalUsedKb` | {'int': 2216} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2216} |
| `boundedLogPssKb` | {'int': 2216} |
| `boxNodeOtherPssKb` | {'int': 2216} |
| `boxSystemPssKb` | {'int': 2216} |
| `cookiePersistPssKb` | {'int': 2216} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2216} |
| `desktopOtherPssKb` | {'int': 2216} |
| `egressTunnelPssKb` | {'int': 2216} |
| `execDaemonPrimaryPssKb` | {'int': 2216} |
| `execDaemonWindowProcesses` | {'int': 2216} |
| `execDaemonWindowPssKb` | {'int': 2216} |
| `exitWatchPssKb` | {'int': 2216} |
| `kind` | {'str': 2216} |
| `memoryTuning` | {'bool': 2216} |
| `memoryWatchPssKb` | {'int': 2216} |
| `picomPssKb` | {'int': 2216} |
| `playwrightServerPssKb` | {'int': 2216} |
| `playwrightWorkerPssKb` | {'int': 2216} |
| `sandHostPssKb` | {'int': 2216} |
| `sessionSyncPssKb` | {'int': 2216} |
| `storeFusePssKb` | {'int': 2216} |
| `supervisorPssKb` | {'int': 2216} |
| `systemdJournaldPssKb` | {'int': 2216} |
| `systemdOtherPssKb` | {'int': 2216} |
| `trustAnchorsPssKb` | {'int': 2216} |
| `uaGovernorPssKb` | {'int': 2216} |
| `unrecognizedNodeProcesses` | {'int': 2216} |
| `unrecognizedNodePssKb` | {'int': 2216} |
| `unrecognizedOtherPssKb` | {'int': 2216} |
| `webBotAuthPssKb` | {'int': 2216} |
| `websockifyPssKb` | {'int': 2216} |
| `windowRouterPssKb` | {'int': 2216} |
| `x11vncPssKb` | {'int': 2216} |
| `xfcePanelPssKb` | {'int': 2216} |
| `xfwm4PssKb` | {'int': 2216} |
| `xvfbPssKb` | {'int': 2216} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 436} |
| `kind` | {'str': 436} |
| `source` | {'str': 436} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2216 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
