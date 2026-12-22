# sandbox_telemetry_parse — 2026-12-22 09:31:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7443236 lines=16144
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7263 |
| `process_role_sample` | 7263 |
| `store_fuse_start` | 1606 |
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
| `chromeBrowserPssKb` | {'int': 7263} |
| `chromeGpuPssKb` | {'int': 7263} |
| `chromeOtherPssKb` | {'int': 7263} |
| `chromeProcesses` | {'int': 7263} |
| `chromeProfiles` | {'int': 7263} |
| `chromeRendererMaxPssKb` | {'int': 7263} |
| `chromeRendererPssKb` | {'int': 7263} |
| `chromeRenderers` | {'int': 7263} |
| `chromeTabs` | {'int': 7263} |
| `chromeTabsProbedProfiles` | {'int': 7263} |
| `chromeUtilityPssKb` | {'int': 7263} |
| `desktopPssKb` | {'int': 7263} |
| `hostPssKb` | {'int': 7263} |
| `kind` | {'str': 7263} |
| `memAvailableKb` | {'int': 7263} |
| `memTotalKb` | {'int': 7263} |
| `otherPssKb` | {'int': 7263} |
| `processes` | {'int': 7263} |
| `pssFallbackProcesses` | {'int': 7263} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7263} |
| `boundedLogPssKb` | {'int': 7263} |
| `boxNodeOtherPssKb` | {'int': 7263} |
| `cookiePersistPssKb` | {'int': 7263} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7263} |
| `execDaemonWindowProcesses` | {'int': 7263} |
| `execDaemonWindowPssKb` | {'int': 7263} |
| `kind` | {'str': 7263} |
| `playwrightServerPssKb` | {'int': 7263} |
| `playwrightWorkerPssKb` | {'int': 7263} |
| `sandHostPssKb` | {'int': 7263} |
| `sessionSyncPssKb` | {'int': 7263} |
| `supervisorPssKb` | {'int': 7263} |
| `uaGovernorPssKb` | {'int': 7263} |
| `unrecognizedNodeProcesses` | {'int': 7263} |
| `unrecognizedNodePssKb` | {'int': 7263} |
| `webBotAuthPssKb` | {'int': 7263} |
| `windowRouterPssKb` | {'int': 7263} |
| `xfcePanelPssKb` | {'int': 7263} |
| `xvfbPssKb` | {'int': 7263} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1606} |
| `kind` | {'str': 1606} |
| `source` | {'str': 1606} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7263 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
