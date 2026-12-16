# sandbox_telemetry_parse — 2026-12-16 04:13:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3269899 lines=7157
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3188 |
| `process_role_sample` | 3188 |
| `store_fuse_start` | 771 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 3188} |
| `chromeGpuPssKb` | {'int': 3188} |
| `chromeOtherPssKb` | {'int': 3188} |
| `chromeProcesses` | {'int': 3188} |
| `chromeProfiles` | {'int': 3188} |
| `chromeRendererMaxPssKb` | {'int': 3188} |
| `chromeRendererPssKb` | {'int': 3188} |
| `chromeRenderers` | {'int': 3188} |
| `chromeTabs` | {'int': 3188} |
| `chromeTabsProbedProfiles` | {'int': 3188} |
| `chromeUtilityPssKb` | {'int': 3188} |
| `desktopPssKb` | {'int': 3188} |
| `hostPssKb` | {'int': 3188} |
| `kind` | {'str': 3188} |
| `memAvailableKb` | {'int': 3188} |
| `memTotalKb` | {'int': 3188} |
| `otherPssKb` | {'int': 3188} |
| `processes` | {'int': 3188} |
| `pssFallbackProcesses` | {'int': 3188} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3188} |
| `boundedLogPssKb` | {'int': 3188} |
| `boxNodeOtherPssKb` | {'int': 3188} |
| `cookiePersistPssKb` | {'int': 3188} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3188} |
| `execDaemonWindowProcesses` | {'int': 3188} |
| `execDaemonWindowPssKb` | {'int': 3188} |
| `kind` | {'str': 3188} |
| `playwrightServerPssKb` | {'int': 3188} |
| `playwrightWorkerPssKb` | {'int': 3188} |
| `sandHostPssKb` | {'int': 3188} |
| `sessionSyncPssKb` | {'int': 3188} |
| `supervisorPssKb` | {'int': 3188} |
| `uaGovernorPssKb` | {'int': 3188} |
| `unrecognizedNodeProcesses` | {'int': 3188} |
| `unrecognizedNodePssKb` | {'int': 3188} |
| `webBotAuthPssKb` | {'int': 3188} |
| `windowRouterPssKb` | {'int': 3188} |
| `xfcePanelPssKb` | {'int': 3188} |
| `xvfbPssKb` | {'int': 3188} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 771} |
| `kind` | {'str': 771} |
| `source` | {'str': 771} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3188 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
