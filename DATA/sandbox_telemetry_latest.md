# sandbox_telemetry_parse — 2027-01-02 06:57:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7376446 lines=10540
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4758 |
| `process_role_sample` | 4758 |
| `store_fuse_start` | 1012 |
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
| `chromeBrowserPssKb` | {'int': 4758} |
| `chromeGpuPssKb` | {'int': 4758} |
| `chromeOtherPssKb` | {'int': 4758} |
| `chromeProcesses` | {'int': 4758} |
| `chromeProfiles` | {'int': 4758} |
| `chromeRendererMaxPssKb` | {'int': 4758} |
| `chromeRendererPssKb` | {'int': 4758} |
| `chromeRenderers` | {'int': 4758} |
| `chromeTabs` | {'int': 4758} |
| `chromeTabsProbedProfiles` | {'int': 4758} |
| `chromeUtilityPssKb` | {'int': 4758} |
| `desktopPssKb` | {'int': 4758} |
| `hostPssKb` | {'int': 4758} |
| `initMode` | {'str': 4758} |
| `kind` | {'str': 4758} |
| `memAvailableKb` | {'int': 4758} |
| `memTotalKb` | {'int': 4758} |
| `memoryTuning` | {'bool': 4758} |
| `otherPssKb` | {'int': 4758} |
| `processes` | {'int': 4758} |
| `pssFallbackProcesses` | {'int': 4758} |
| `pssShmemKb` | {'int': 4758} |
| `shmemKb` | {'int': 4758} |
| `systemdProcesses` | {'int': 4758} |
| `systemdPssKb` | {'int': 4758} |
| `tmpfsDevShmKb` | {'int': 4758} |
| `tmpfsOtherKb` | {'int': 4758} |
| `tmpfsRunKb` | {'int': 4758} |
| `tmpfsRunUserKb` | {'int': 4758} |
| `tmpfsTailnetKb` | {'int': 4758} |
| `tmpfsTotalUsedKb` | {'int': 4758} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4758} |
| `boundedLogPssKb` | {'int': 4758} |
| `boxNodeOtherPssKb` | {'int': 4758} |
| `boxSystemPssKb` | {'int': 4758} |
| `cookiePersistPssKb` | {'int': 4758} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4758} |
| `desktopOtherPssKb` | {'int': 4758} |
| `egressTunnelPssKb` | {'int': 4758} |
| `execDaemonPrimaryPssKb` | {'int': 4758} |
| `execDaemonWindowProcesses` | {'int': 4758} |
| `execDaemonWindowPssKb` | {'int': 4758} |
| `exitWatchPssKb` | {'int': 4758} |
| `kind` | {'str': 4758} |
| `memoryTuning` | {'bool': 4758} |
| `memoryWatchPssKb` | {'int': 4758} |
| `picomPssKb` | {'int': 4758} |
| `playwrightServerPssKb` | {'int': 4758} |
| `playwrightWorkerPssKb` | {'int': 4758} |
| `sandHostPssKb` | {'int': 4758} |
| `sessionSyncPssKb` | {'int': 4758} |
| `storeFusePssKb` | {'int': 4758} |
| `supervisorPssKb` | {'int': 4758} |
| `systemdJournaldPssKb` | {'int': 4758} |
| `systemdOtherPssKb` | {'int': 4758} |
| `trustAnchorsPssKb` | {'int': 4758} |
| `uaGovernorPssKb` | {'int': 4758} |
| `unrecognizedNodeProcesses` | {'int': 4758} |
| `unrecognizedNodePssKb` | {'int': 4758} |
| `unrecognizedOtherPssKb` | {'int': 4758} |
| `webBotAuthPssKb` | {'int': 4758} |
| `websockifyPssKb` | {'int': 4758} |
| `windowRouterPssKb` | {'int': 4758} |
| `x11vncPssKb` | {'int': 4758} |
| `xfcePanelPssKb` | {'int': 4758} |
| `xfwm4PssKb` | {'int': 4758} |
| `xvfbPssKb` | {'int': 4758} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1012} |
| `kind` | {'str': 1012} |
| `source` | {'str': 1012} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4758 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
