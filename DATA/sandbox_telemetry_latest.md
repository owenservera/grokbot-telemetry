# sandbox_telemetry_parse — 2027-01-02 06:46:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7364018 lines=10522
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4750 |
| `process_role_sample` | 4750 |
| `store_fuse_start` | 1010 |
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
| `chromeBrowserPssKb` | {'int': 4750} |
| `chromeGpuPssKb` | {'int': 4750} |
| `chromeOtherPssKb` | {'int': 4750} |
| `chromeProcesses` | {'int': 4750} |
| `chromeProfiles` | {'int': 4750} |
| `chromeRendererMaxPssKb` | {'int': 4750} |
| `chromeRendererPssKb` | {'int': 4750} |
| `chromeRenderers` | {'int': 4750} |
| `chromeTabs` | {'int': 4750} |
| `chromeTabsProbedProfiles` | {'int': 4750} |
| `chromeUtilityPssKb` | {'int': 4750} |
| `desktopPssKb` | {'int': 4750} |
| `hostPssKb` | {'int': 4750} |
| `initMode` | {'str': 4750} |
| `kind` | {'str': 4750} |
| `memAvailableKb` | {'int': 4750} |
| `memTotalKb` | {'int': 4750} |
| `memoryTuning` | {'bool': 4750} |
| `otherPssKb` | {'int': 4750} |
| `processes` | {'int': 4750} |
| `pssFallbackProcesses` | {'int': 4750} |
| `pssShmemKb` | {'int': 4750} |
| `shmemKb` | {'int': 4750} |
| `systemdProcesses` | {'int': 4750} |
| `systemdPssKb` | {'int': 4750} |
| `tmpfsDevShmKb` | {'int': 4750} |
| `tmpfsOtherKb` | {'int': 4750} |
| `tmpfsRunKb` | {'int': 4750} |
| `tmpfsRunUserKb` | {'int': 4750} |
| `tmpfsTailnetKb` | {'int': 4750} |
| `tmpfsTotalUsedKb` | {'int': 4750} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4750} |
| `boundedLogPssKb` | {'int': 4750} |
| `boxNodeOtherPssKb` | {'int': 4750} |
| `boxSystemPssKb` | {'int': 4750} |
| `cookiePersistPssKb` | {'int': 4750} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4750} |
| `desktopOtherPssKb` | {'int': 4750} |
| `egressTunnelPssKb` | {'int': 4750} |
| `execDaemonPrimaryPssKb` | {'int': 4750} |
| `execDaemonWindowProcesses` | {'int': 4750} |
| `execDaemonWindowPssKb` | {'int': 4750} |
| `exitWatchPssKb` | {'int': 4750} |
| `kind` | {'str': 4750} |
| `memoryTuning` | {'bool': 4750} |
| `memoryWatchPssKb` | {'int': 4750} |
| `picomPssKb` | {'int': 4750} |
| `playwrightServerPssKb` | {'int': 4750} |
| `playwrightWorkerPssKb` | {'int': 4750} |
| `sandHostPssKb` | {'int': 4750} |
| `sessionSyncPssKb` | {'int': 4750} |
| `storeFusePssKb` | {'int': 4750} |
| `supervisorPssKb` | {'int': 4750} |
| `systemdJournaldPssKb` | {'int': 4750} |
| `systemdOtherPssKb` | {'int': 4750} |
| `trustAnchorsPssKb` | {'int': 4750} |
| `uaGovernorPssKb` | {'int': 4750} |
| `unrecognizedNodeProcesses` | {'int': 4750} |
| `unrecognizedNodePssKb` | {'int': 4750} |
| `unrecognizedOtherPssKb` | {'int': 4750} |
| `webBotAuthPssKb` | {'int': 4750} |
| `websockifyPssKb` | {'int': 4750} |
| `windowRouterPssKb` | {'int': 4750} |
| `x11vncPssKb` | {'int': 4750} |
| `xfcePanelPssKb` | {'int': 4750} |
| `xfwm4PssKb` | {'int': 4750} |
| `xvfbPssKb` | {'int': 4750} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1010} |
| `kind` | {'str': 1010} |
| `source` | {'str': 1010} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4750 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
