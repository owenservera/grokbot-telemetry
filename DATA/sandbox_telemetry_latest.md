# sandbox_telemetry_parse — 2026-12-14 16:39:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1747613 lines=3854
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1707 |
| `process_role_sample` | 1707 |
| `store_fuse_start` | 432 |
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
| `chromeBrowserPssKb` | {'int': 1707} |
| `chromeGpuPssKb` | {'int': 1707} |
| `chromeOtherPssKb` | {'int': 1707} |
| `chromeProcesses` | {'int': 1707} |
| `chromeProfiles` | {'int': 1707} |
| `chromeRendererMaxPssKb` | {'int': 1707} |
| `chromeRendererPssKb` | {'int': 1707} |
| `chromeRenderers` | {'int': 1707} |
| `chromeTabs` | {'int': 1707} |
| `chromeTabsProbedProfiles` | {'int': 1707} |
| `chromeUtilityPssKb` | {'int': 1707} |
| `desktopPssKb` | {'int': 1707} |
| `hostPssKb` | {'int': 1707} |
| `kind` | {'str': 1707} |
| `memAvailableKb` | {'int': 1707} |
| `memTotalKb` | {'int': 1707} |
| `otherPssKb` | {'int': 1707} |
| `processes` | {'int': 1707} |
| `pssFallbackProcesses` | {'int': 1707} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1707} |
| `boundedLogPssKb` | {'int': 1707} |
| `boxNodeOtherPssKb` | {'int': 1707} |
| `cookiePersistPssKb` | {'int': 1707} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1707} |
| `execDaemonWindowProcesses` | {'int': 1707} |
| `execDaemonWindowPssKb` | {'int': 1707} |
| `kind` | {'str': 1707} |
| `playwrightServerPssKb` | {'int': 1707} |
| `playwrightWorkerPssKb` | {'int': 1707} |
| `sandHostPssKb` | {'int': 1707} |
| `sessionSyncPssKb` | {'int': 1707} |
| `supervisorPssKb` | {'int': 1707} |
| `uaGovernorPssKb` | {'int': 1707} |
| `unrecognizedNodeProcesses` | {'int': 1707} |
| `unrecognizedNodePssKb` | {'int': 1707} |
| `webBotAuthPssKb` | {'int': 1707} |
| `windowRouterPssKb` | {'int': 1707} |
| `xfcePanelPssKb` | {'int': 1707} |
| `xvfbPssKb` | {'int': 1707} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 432} |
| `kind` | {'str': 432} |
| `source` | {'str': 432} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1707 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
