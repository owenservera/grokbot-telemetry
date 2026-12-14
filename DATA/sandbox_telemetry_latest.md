# sandbox_telemetry_parse — 2026-12-14 22:18:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1972136 lines=4347
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1925 |
| `process_role_sample` | 1925 |
| `store_fuse_start` | 489 |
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
| `chromeBrowserPssKb` | {'int': 1925} |
| `chromeGpuPssKb` | {'int': 1925} |
| `chromeOtherPssKb` | {'int': 1925} |
| `chromeProcesses` | {'int': 1925} |
| `chromeProfiles` | {'int': 1925} |
| `chromeRendererMaxPssKb` | {'int': 1925} |
| `chromeRendererPssKb` | {'int': 1925} |
| `chromeRenderers` | {'int': 1925} |
| `chromeTabs` | {'int': 1925} |
| `chromeTabsProbedProfiles` | {'int': 1925} |
| `chromeUtilityPssKb` | {'int': 1925} |
| `desktopPssKb` | {'int': 1925} |
| `hostPssKb` | {'int': 1925} |
| `kind` | {'str': 1925} |
| `memAvailableKb` | {'int': 1925} |
| `memTotalKb` | {'int': 1925} |
| `otherPssKb` | {'int': 1925} |
| `processes` | {'int': 1925} |
| `pssFallbackProcesses` | {'int': 1925} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1925} |
| `boundedLogPssKb` | {'int': 1925} |
| `boxNodeOtherPssKb` | {'int': 1925} |
| `cookiePersistPssKb` | {'int': 1925} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1925} |
| `execDaemonWindowProcesses` | {'int': 1925} |
| `execDaemonWindowPssKb` | {'int': 1925} |
| `kind` | {'str': 1925} |
| `playwrightServerPssKb` | {'int': 1925} |
| `playwrightWorkerPssKb` | {'int': 1925} |
| `sandHostPssKb` | {'int': 1925} |
| `sessionSyncPssKb` | {'int': 1925} |
| `supervisorPssKb` | {'int': 1925} |
| `uaGovernorPssKb` | {'int': 1925} |
| `unrecognizedNodeProcesses` | {'int': 1925} |
| `unrecognizedNodePssKb` | {'int': 1925} |
| `webBotAuthPssKb` | {'int': 1925} |
| `windowRouterPssKb` | {'int': 1925} |
| `xfcePanelPssKb` | {'int': 1925} |
| `xvfbPssKb` | {'int': 1925} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 489} |
| `kind` | {'str': 489} |
| `source` | {'str': 489} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1925 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
