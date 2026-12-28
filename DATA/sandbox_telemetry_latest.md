# sandbox_telemetry_parse — 2026-12-28 18:23:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=276456 lines=401
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 178 |
| `process_role_sample` | 178 |
| `store_fuse_start` | 37 |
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
| `chromeBrowserPssKb` | {'int': 178} |
| `chromeGpuPssKb` | {'int': 178} |
| `chromeOtherPssKb` | {'int': 178} |
| `chromeProcesses` | {'int': 178} |
| `chromeProfiles` | {'int': 178} |
| `chromeRendererMaxPssKb` | {'int': 178} |
| `chromeRendererPssKb` | {'int': 178} |
| `chromeRenderers` | {'int': 178} |
| `chromeTabs` | {'int': 178} |
| `chromeTabsProbedProfiles` | {'int': 178} |
| `chromeUtilityPssKb` | {'int': 178} |
| `desktopPssKb` | {'int': 178} |
| `hostPssKb` | {'int': 178} |
| `initMode` | {'str': 178} |
| `kind` | {'str': 178} |
| `memAvailableKb` | {'int': 178} |
| `memTotalKb` | {'int': 178} |
| `memoryTuning` | {'bool': 178} |
| `otherPssKb` | {'int': 178} |
| `processes` | {'int': 178} |
| `pssFallbackProcesses` | {'int': 178} |
| `pssShmemKb` | {'int': 178} |
| `shmemKb` | {'int': 178} |
| `systemdProcesses` | {'int': 178} |
| `systemdPssKb` | {'int': 178} |
| `tmpfsDevShmKb` | {'int': 178} |
| `tmpfsOtherKb` | {'int': 178} |
| `tmpfsRunKb` | {'int': 178} |
| `tmpfsRunUserKb` | {'int': 178} |
| `tmpfsTailnetKb` | {'int': 178} |
| `tmpfsTotalUsedKb` | {'int': 178} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 178} |
| `boundedLogPssKb` | {'int': 178} |
| `boxNodeOtherPssKb` | {'int': 178} |
| `boxSystemPssKb` | {'int': 178} |
| `cookiePersistPssKb` | {'int': 178} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 178} |
| `desktopOtherPssKb` | {'int': 178} |
| `egressTunnelPssKb` | {'int': 178} |
| `execDaemonPrimaryPssKb` | {'int': 178} |
| `execDaemonWindowProcesses` | {'int': 178} |
| `execDaemonWindowPssKb` | {'int': 178} |
| `exitWatchPssKb` | {'int': 178} |
| `kind` | {'str': 178} |
| `memoryTuning` | {'bool': 178} |
| `memoryWatchPssKb` | {'int': 178} |
| `picomPssKb` | {'int': 178} |
| `playwrightServerPssKb` | {'int': 178} |
| `playwrightWorkerPssKb` | {'int': 178} |
| `sandHostPssKb` | {'int': 178} |
| `sessionSyncPssKb` | {'int': 178} |
| `storeFusePssKb` | {'int': 178} |
| `supervisorPssKb` | {'int': 178} |
| `systemdJournaldPssKb` | {'int': 178} |
| `systemdOtherPssKb` | {'int': 178} |
| `trustAnchorsPssKb` | {'int': 178} |
| `uaGovernorPssKb` | {'int': 178} |
| `unrecognizedNodeProcesses` | {'int': 178} |
| `unrecognizedNodePssKb` | {'int': 178} |
| `unrecognizedOtherPssKb` | {'int': 178} |
| `webBotAuthPssKb` | {'int': 178} |
| `websockifyPssKb` | {'int': 178} |
| `windowRouterPssKb` | {'int': 178} |
| `x11vncPssKb` | {'int': 178} |
| `xfcePanelPssKb` | {'int': 178} |
| `xfwm4PssKb` | {'int': 178} |
| `xvfbPssKb` | {'int': 178} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 37} |
| `kind` | {'str': 37} |
| `source` | {'str': 37} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=178 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
