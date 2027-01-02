# sandbox_telemetry_parse — 2027-01-02 05:09:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7256870 lines=10367
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4681 |
| `process_role_sample` | 4681 |
| `store_fuse_start` | 993 |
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
| `chromeBrowserPssKb` | {'int': 4681} |
| `chromeGpuPssKb` | {'int': 4681} |
| `chromeOtherPssKb` | {'int': 4681} |
| `chromeProcesses` | {'int': 4681} |
| `chromeProfiles` | {'int': 4681} |
| `chromeRendererMaxPssKb` | {'int': 4681} |
| `chromeRendererPssKb` | {'int': 4681} |
| `chromeRenderers` | {'int': 4681} |
| `chromeTabs` | {'int': 4681} |
| `chromeTabsProbedProfiles` | {'int': 4681} |
| `chromeUtilityPssKb` | {'int': 4681} |
| `desktopPssKb` | {'int': 4681} |
| `hostPssKb` | {'int': 4681} |
| `initMode` | {'str': 4681} |
| `kind` | {'str': 4681} |
| `memAvailableKb` | {'int': 4681} |
| `memTotalKb` | {'int': 4681} |
| `memoryTuning` | {'bool': 4681} |
| `otherPssKb` | {'int': 4681} |
| `processes` | {'int': 4681} |
| `pssFallbackProcesses` | {'int': 4681} |
| `pssShmemKb` | {'int': 4681} |
| `shmemKb` | {'int': 4681} |
| `systemdProcesses` | {'int': 4681} |
| `systemdPssKb` | {'int': 4681} |
| `tmpfsDevShmKb` | {'int': 4681} |
| `tmpfsOtherKb` | {'int': 4681} |
| `tmpfsRunKb` | {'int': 4681} |
| `tmpfsRunUserKb` | {'int': 4681} |
| `tmpfsTailnetKb` | {'int': 4681} |
| `tmpfsTotalUsedKb` | {'int': 4681} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4681} |
| `boundedLogPssKb` | {'int': 4681} |
| `boxNodeOtherPssKb` | {'int': 4681} |
| `boxSystemPssKb` | {'int': 4681} |
| `cookiePersistPssKb` | {'int': 4681} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4681} |
| `desktopOtherPssKb` | {'int': 4681} |
| `egressTunnelPssKb` | {'int': 4681} |
| `execDaemonPrimaryPssKb` | {'int': 4681} |
| `execDaemonWindowProcesses` | {'int': 4681} |
| `execDaemonWindowPssKb` | {'int': 4681} |
| `exitWatchPssKb` | {'int': 4681} |
| `kind` | {'str': 4681} |
| `memoryTuning` | {'bool': 4681} |
| `memoryWatchPssKb` | {'int': 4681} |
| `picomPssKb` | {'int': 4681} |
| `playwrightServerPssKb` | {'int': 4681} |
| `playwrightWorkerPssKb` | {'int': 4681} |
| `sandHostPssKb` | {'int': 4681} |
| `sessionSyncPssKb` | {'int': 4681} |
| `storeFusePssKb` | {'int': 4681} |
| `supervisorPssKb` | {'int': 4681} |
| `systemdJournaldPssKb` | {'int': 4681} |
| `systemdOtherPssKb` | {'int': 4681} |
| `trustAnchorsPssKb` | {'int': 4681} |
| `uaGovernorPssKb` | {'int': 4681} |
| `unrecognizedNodeProcesses` | {'int': 4681} |
| `unrecognizedNodePssKb` | {'int': 4681} |
| `unrecognizedOtherPssKb` | {'int': 4681} |
| `webBotAuthPssKb` | {'int': 4681} |
| `websockifyPssKb` | {'int': 4681} |
| `windowRouterPssKb` | {'int': 4681} |
| `x11vncPssKb` | {'int': 4681} |
| `xfcePanelPssKb` | {'int': 4681} |
| `xfwm4PssKb` | {'int': 4681} |
| `xvfbPssKb` | {'int': 4681} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 993} |
| `kind` | {'str': 993} |
| `source` | {'str': 993} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4681 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
