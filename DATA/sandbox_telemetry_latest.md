# sandbox_telemetry_parse — 2026-12-21 02:35:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6602427 lines=14325
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6441 |
| `process_role_sample` | 6441 |
| `store_fuse_start` | 1431 |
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
| `chromeBrowserPssKb` | {'int': 6441} |
| `chromeGpuPssKb` | {'int': 6441} |
| `chromeOtherPssKb` | {'int': 6441} |
| `chromeProcesses` | {'int': 6441} |
| `chromeProfiles` | {'int': 6441} |
| `chromeRendererMaxPssKb` | {'int': 6441} |
| `chromeRendererPssKb` | {'int': 6441} |
| `chromeRenderers` | {'int': 6441} |
| `chromeTabs` | {'int': 6441} |
| `chromeTabsProbedProfiles` | {'int': 6441} |
| `chromeUtilityPssKb` | {'int': 6441} |
| `desktopPssKb` | {'int': 6441} |
| `hostPssKb` | {'int': 6441} |
| `kind` | {'str': 6441} |
| `memAvailableKb` | {'int': 6441} |
| `memTotalKb` | {'int': 6441} |
| `otherPssKb` | {'int': 6441} |
| `processes` | {'int': 6441} |
| `pssFallbackProcesses` | {'int': 6441} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6441} |
| `boundedLogPssKb` | {'int': 6441} |
| `boxNodeOtherPssKb` | {'int': 6441} |
| `cookiePersistPssKb` | {'int': 6441} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6441} |
| `execDaemonWindowProcesses` | {'int': 6441} |
| `execDaemonWindowPssKb` | {'int': 6441} |
| `kind` | {'str': 6441} |
| `playwrightServerPssKb` | {'int': 6441} |
| `playwrightWorkerPssKb` | {'int': 6441} |
| `sandHostPssKb` | {'int': 6441} |
| `sessionSyncPssKb` | {'int': 6441} |
| `supervisorPssKb` | {'int': 6441} |
| `uaGovernorPssKb` | {'int': 6441} |
| `unrecognizedNodeProcesses` | {'int': 6441} |
| `unrecognizedNodePssKb` | {'int': 6441} |
| `webBotAuthPssKb` | {'int': 6441} |
| `windowRouterPssKb` | {'int': 6441} |
| `xfcePanelPssKb` | {'int': 6441} |
| `xvfbPssKb` | {'int': 6441} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1431} |
| `kind` | {'str': 1431} |
| `source` | {'str': 1431} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6441 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
