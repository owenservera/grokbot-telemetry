# sandbox_telemetry_parse — 2026-12-15 06:18:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2322821 lines=5100
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2267 |
| `process_role_sample` | 2267 |
| `store_fuse_start` | 558 |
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
| `chromeBrowserPssKb` | {'int': 2267} |
| `chromeGpuPssKb` | {'int': 2267} |
| `chromeOtherPssKb` | {'int': 2267} |
| `chromeProcesses` | {'int': 2267} |
| `chromeProfiles` | {'int': 2267} |
| `chromeRendererMaxPssKb` | {'int': 2267} |
| `chromeRendererPssKb` | {'int': 2267} |
| `chromeRenderers` | {'int': 2267} |
| `chromeTabs` | {'int': 2267} |
| `chromeTabsProbedProfiles` | {'int': 2267} |
| `chromeUtilityPssKb` | {'int': 2267} |
| `desktopPssKb` | {'int': 2267} |
| `hostPssKb` | {'int': 2267} |
| `kind` | {'str': 2267} |
| `memAvailableKb` | {'int': 2267} |
| `memTotalKb` | {'int': 2267} |
| `otherPssKb` | {'int': 2267} |
| `processes` | {'int': 2267} |
| `pssFallbackProcesses` | {'int': 2267} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2267} |
| `boundedLogPssKb` | {'int': 2267} |
| `boxNodeOtherPssKb` | {'int': 2267} |
| `cookiePersistPssKb` | {'int': 2267} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2267} |
| `execDaemonWindowProcesses` | {'int': 2267} |
| `execDaemonWindowPssKb` | {'int': 2267} |
| `kind` | {'str': 2267} |
| `playwrightServerPssKb` | {'int': 2267} |
| `playwrightWorkerPssKb` | {'int': 2267} |
| `sandHostPssKb` | {'int': 2267} |
| `sessionSyncPssKb` | {'int': 2267} |
| `supervisorPssKb` | {'int': 2267} |
| `uaGovernorPssKb` | {'int': 2267} |
| `unrecognizedNodeProcesses` | {'int': 2267} |
| `unrecognizedNodePssKb` | {'int': 2267} |
| `webBotAuthPssKb` | {'int': 2267} |
| `windowRouterPssKb` | {'int': 2267} |
| `xfcePanelPssKb` | {'int': 2267} |
| `xvfbPssKb` | {'int': 2267} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 558} |
| `kind` | {'str': 558} |
| `source` | {'str': 558} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2267 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
