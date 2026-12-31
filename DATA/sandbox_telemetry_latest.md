# sandbox_telemetry_parse — 2026-12-31 17:09:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4954654 lines=7058
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3197 |
| `process_role_sample` | 3197 |
| `store_fuse_start` | 652 |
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
| `chromeBrowserPssKb` | {'int': 3197} |
| `chromeGpuPssKb` | {'int': 3197} |
| `chromeOtherPssKb` | {'int': 3197} |
| `chromeProcesses` | {'int': 3197} |
| `chromeProfiles` | {'int': 3197} |
| `chromeRendererMaxPssKb` | {'int': 3197} |
| `chromeRendererPssKb` | {'int': 3197} |
| `chromeRenderers` | {'int': 3197} |
| `chromeTabs` | {'int': 3197} |
| `chromeTabsProbedProfiles` | {'int': 3197} |
| `chromeUtilityPssKb` | {'int': 3197} |
| `desktopPssKb` | {'int': 3197} |
| `hostPssKb` | {'int': 3197} |
| `initMode` | {'str': 3197} |
| `kind` | {'str': 3197} |
| `memAvailableKb` | {'int': 3197} |
| `memTotalKb` | {'int': 3197} |
| `memoryTuning` | {'bool': 3197} |
| `otherPssKb` | {'int': 3197} |
| `processes` | {'int': 3197} |
| `pssFallbackProcesses` | {'int': 3197} |
| `pssShmemKb` | {'int': 3197} |
| `shmemKb` | {'int': 3197} |
| `systemdProcesses` | {'int': 3197} |
| `systemdPssKb` | {'int': 3197} |
| `tmpfsDevShmKb` | {'int': 3197} |
| `tmpfsOtherKb` | {'int': 3197} |
| `tmpfsRunKb` | {'int': 3197} |
| `tmpfsRunUserKb` | {'int': 3197} |
| `tmpfsTailnetKb` | {'int': 3197} |
| `tmpfsTotalUsedKb` | {'int': 3197} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3197} |
| `boundedLogPssKb` | {'int': 3197} |
| `boxNodeOtherPssKb` | {'int': 3197} |
| `boxSystemPssKb` | {'int': 3197} |
| `cookiePersistPssKb` | {'int': 3197} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3197} |
| `desktopOtherPssKb` | {'int': 3197} |
| `egressTunnelPssKb` | {'int': 3197} |
| `execDaemonPrimaryPssKb` | {'int': 3197} |
| `execDaemonWindowProcesses` | {'int': 3197} |
| `execDaemonWindowPssKb` | {'int': 3197} |
| `exitWatchPssKb` | {'int': 3197} |
| `kind` | {'str': 3197} |
| `memoryTuning` | {'bool': 3197} |
| `memoryWatchPssKb` | {'int': 3197} |
| `picomPssKb` | {'int': 3197} |
| `playwrightServerPssKb` | {'int': 3197} |
| `playwrightWorkerPssKb` | {'int': 3197} |
| `sandHostPssKb` | {'int': 3197} |
| `sessionSyncPssKb` | {'int': 3197} |
| `storeFusePssKb` | {'int': 3197} |
| `supervisorPssKb` | {'int': 3197} |
| `systemdJournaldPssKb` | {'int': 3197} |
| `systemdOtherPssKb` | {'int': 3197} |
| `trustAnchorsPssKb` | {'int': 3197} |
| `uaGovernorPssKb` | {'int': 3197} |
| `unrecognizedNodeProcesses` | {'int': 3197} |
| `unrecognizedNodePssKb` | {'int': 3197} |
| `unrecognizedOtherPssKb` | {'int': 3197} |
| `webBotAuthPssKb` | {'int': 3197} |
| `websockifyPssKb` | {'int': 3197} |
| `windowRouterPssKb` | {'int': 3197} |
| `x11vncPssKb` | {'int': 3197} |
| `xfcePanelPssKb` | {'int': 3197} |
| `xfwm4PssKb` | {'int': 3197} |
| `xvfbPssKb` | {'int': 3197} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 652} |
| `kind` | {'str': 652} |
| `source` | {'str': 652} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3197 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
