# sandbox_telemetry_parse — 2026-12-31 06:22:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4261241 lines=6062
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2750 |
| `process_role_sample` | 2750 |
| `store_fuse_start` | 550 |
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
| `chromeBrowserPssKb` | {'int': 2750} |
| `chromeGpuPssKb` | {'int': 2750} |
| `chromeOtherPssKb` | {'int': 2750} |
| `chromeProcesses` | {'int': 2750} |
| `chromeProfiles` | {'int': 2750} |
| `chromeRendererMaxPssKb` | {'int': 2750} |
| `chromeRendererPssKb` | {'int': 2750} |
| `chromeRenderers` | {'int': 2750} |
| `chromeTabs` | {'int': 2750} |
| `chromeTabsProbedProfiles` | {'int': 2750} |
| `chromeUtilityPssKb` | {'int': 2750} |
| `desktopPssKb` | {'int': 2750} |
| `hostPssKb` | {'int': 2750} |
| `initMode` | {'str': 2750} |
| `kind` | {'str': 2750} |
| `memAvailableKb` | {'int': 2750} |
| `memTotalKb` | {'int': 2750} |
| `memoryTuning` | {'bool': 2750} |
| `otherPssKb` | {'int': 2750} |
| `processes` | {'int': 2750} |
| `pssFallbackProcesses` | {'int': 2750} |
| `pssShmemKb` | {'int': 2750} |
| `shmemKb` | {'int': 2750} |
| `systemdProcesses` | {'int': 2750} |
| `systemdPssKb` | {'int': 2750} |
| `tmpfsDevShmKb` | {'int': 2750} |
| `tmpfsOtherKb` | {'int': 2750} |
| `tmpfsRunKb` | {'int': 2750} |
| `tmpfsRunUserKb` | {'int': 2750} |
| `tmpfsTailnetKb` | {'int': 2750} |
| `tmpfsTotalUsedKb` | {'int': 2750} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2750} |
| `boundedLogPssKb` | {'int': 2750} |
| `boxNodeOtherPssKb` | {'int': 2750} |
| `boxSystemPssKb` | {'int': 2750} |
| `cookiePersistPssKb` | {'int': 2750} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2750} |
| `desktopOtherPssKb` | {'int': 2750} |
| `egressTunnelPssKb` | {'int': 2750} |
| `execDaemonPrimaryPssKb` | {'int': 2750} |
| `execDaemonWindowProcesses` | {'int': 2750} |
| `execDaemonWindowPssKb` | {'int': 2750} |
| `exitWatchPssKb` | {'int': 2750} |
| `kind` | {'str': 2750} |
| `memoryTuning` | {'bool': 2750} |
| `memoryWatchPssKb` | {'int': 2750} |
| `picomPssKb` | {'int': 2750} |
| `playwrightServerPssKb` | {'int': 2750} |
| `playwrightWorkerPssKb` | {'int': 2750} |
| `sandHostPssKb` | {'int': 2750} |
| `sessionSyncPssKb` | {'int': 2750} |
| `storeFusePssKb` | {'int': 2750} |
| `supervisorPssKb` | {'int': 2750} |
| `systemdJournaldPssKb` | {'int': 2750} |
| `systemdOtherPssKb` | {'int': 2750} |
| `trustAnchorsPssKb` | {'int': 2750} |
| `uaGovernorPssKb` | {'int': 2750} |
| `unrecognizedNodeProcesses` | {'int': 2750} |
| `unrecognizedNodePssKb` | {'int': 2750} |
| `unrecognizedOtherPssKb` | {'int': 2750} |
| `webBotAuthPssKb` | {'int': 2750} |
| `websockifyPssKb` | {'int': 2750} |
| `windowRouterPssKb` | {'int': 2750} |
| `x11vncPssKb` | {'int': 2750} |
| `xfcePanelPssKb` | {'int': 2750} |
| `xfwm4PssKb` | {'int': 2750} |
| `xvfbPssKb` | {'int': 2750} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 550} |
| `kind` | {'str': 550} |
| `source` | {'str': 550} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2750 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
