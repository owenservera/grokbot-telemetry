# sandbox_telemetry_parse — 2026-12-16 09:58:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3517390 lines=7689
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3429 |
| `process_role_sample` | 3429 |
| `store_fuse_start` | 821 |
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
| `chromeBrowserPssKb` | {'int': 3429} |
| `chromeGpuPssKb` | {'int': 3429} |
| `chromeOtherPssKb` | {'int': 3429} |
| `chromeProcesses` | {'int': 3429} |
| `chromeProfiles` | {'int': 3429} |
| `chromeRendererMaxPssKb` | {'int': 3429} |
| `chromeRendererPssKb` | {'int': 3429} |
| `chromeRenderers` | {'int': 3429} |
| `chromeTabs` | {'int': 3429} |
| `chromeTabsProbedProfiles` | {'int': 3429} |
| `chromeUtilityPssKb` | {'int': 3429} |
| `desktopPssKb` | {'int': 3429} |
| `hostPssKb` | {'int': 3429} |
| `kind` | {'str': 3429} |
| `memAvailableKb` | {'int': 3429} |
| `memTotalKb` | {'int': 3429} |
| `otherPssKb` | {'int': 3429} |
| `processes` | {'int': 3429} |
| `pssFallbackProcesses` | {'int': 3429} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3429} |
| `boundedLogPssKb` | {'int': 3429} |
| `boxNodeOtherPssKb` | {'int': 3429} |
| `cookiePersistPssKb` | {'int': 3429} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3429} |
| `execDaemonWindowProcesses` | {'int': 3429} |
| `execDaemonWindowPssKb` | {'int': 3429} |
| `kind` | {'str': 3429} |
| `playwrightServerPssKb` | {'int': 3429} |
| `playwrightWorkerPssKb` | {'int': 3429} |
| `sandHostPssKb` | {'int': 3429} |
| `sessionSyncPssKb` | {'int': 3429} |
| `supervisorPssKb` | {'int': 3429} |
| `uaGovernorPssKb` | {'int': 3429} |
| `unrecognizedNodeProcesses` | {'int': 3429} |
| `unrecognizedNodePssKb` | {'int': 3429} |
| `webBotAuthPssKb` | {'int': 3429} |
| `windowRouterPssKb` | {'int': 3429} |
| `xfcePanelPssKb` | {'int': 3429} |
| `xvfbPssKb` | {'int': 3429} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 821} |
| `kind` | {'str': 821} |
| `source` | {'str': 821} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3429 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
