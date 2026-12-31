# sandbox_telemetry_parse — 2026-12-31 08:49:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4408654 lines=6274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2845 |
| `process_role_sample` | 2845 |
| `store_fuse_start` | 572 |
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
| `chromeBrowserPssKb` | {'int': 2845} |
| `chromeGpuPssKb` | {'int': 2845} |
| `chromeOtherPssKb` | {'int': 2845} |
| `chromeProcesses` | {'int': 2845} |
| `chromeProfiles` | {'int': 2845} |
| `chromeRendererMaxPssKb` | {'int': 2845} |
| `chromeRendererPssKb` | {'int': 2845} |
| `chromeRenderers` | {'int': 2845} |
| `chromeTabs` | {'int': 2845} |
| `chromeTabsProbedProfiles` | {'int': 2845} |
| `chromeUtilityPssKb` | {'int': 2845} |
| `desktopPssKb` | {'int': 2845} |
| `hostPssKb` | {'int': 2845} |
| `initMode` | {'str': 2845} |
| `kind` | {'str': 2845} |
| `memAvailableKb` | {'int': 2845} |
| `memTotalKb` | {'int': 2845} |
| `memoryTuning` | {'bool': 2845} |
| `otherPssKb` | {'int': 2845} |
| `processes` | {'int': 2845} |
| `pssFallbackProcesses` | {'int': 2845} |
| `pssShmemKb` | {'int': 2845} |
| `shmemKb` | {'int': 2845} |
| `systemdProcesses` | {'int': 2845} |
| `systemdPssKb` | {'int': 2845} |
| `tmpfsDevShmKb` | {'int': 2845} |
| `tmpfsOtherKb` | {'int': 2845} |
| `tmpfsRunKb` | {'int': 2845} |
| `tmpfsRunUserKb` | {'int': 2845} |
| `tmpfsTailnetKb` | {'int': 2845} |
| `tmpfsTotalUsedKb` | {'int': 2845} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2845} |
| `boundedLogPssKb` | {'int': 2845} |
| `boxNodeOtherPssKb` | {'int': 2845} |
| `boxSystemPssKb` | {'int': 2845} |
| `cookiePersistPssKb` | {'int': 2845} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2845} |
| `desktopOtherPssKb` | {'int': 2845} |
| `egressTunnelPssKb` | {'int': 2845} |
| `execDaemonPrimaryPssKb` | {'int': 2845} |
| `execDaemonWindowProcesses` | {'int': 2845} |
| `execDaemonWindowPssKb` | {'int': 2845} |
| `exitWatchPssKb` | {'int': 2845} |
| `kind` | {'str': 2845} |
| `memoryTuning` | {'bool': 2845} |
| `memoryWatchPssKb` | {'int': 2845} |
| `picomPssKb` | {'int': 2845} |
| `playwrightServerPssKb` | {'int': 2845} |
| `playwrightWorkerPssKb` | {'int': 2845} |
| `sandHostPssKb` | {'int': 2845} |
| `sessionSyncPssKb` | {'int': 2845} |
| `storeFusePssKb` | {'int': 2845} |
| `supervisorPssKb` | {'int': 2845} |
| `systemdJournaldPssKb` | {'int': 2845} |
| `systemdOtherPssKb` | {'int': 2845} |
| `trustAnchorsPssKb` | {'int': 2845} |
| `uaGovernorPssKb` | {'int': 2845} |
| `unrecognizedNodeProcesses` | {'int': 2845} |
| `unrecognizedNodePssKb` | {'int': 2845} |
| `unrecognizedOtherPssKb` | {'int': 2845} |
| `webBotAuthPssKb` | {'int': 2845} |
| `websockifyPssKb` | {'int': 2845} |
| `windowRouterPssKb` | {'int': 2845} |
| `x11vncPssKb` | {'int': 2845} |
| `xfcePanelPssKb` | {'int': 2845} |
| `xfwm4PssKb` | {'int': 2845} |
| `xvfbPssKb` | {'int': 2845} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 572} |
| `kind` | {'str': 572} |
| `source` | {'str': 572} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2845 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
