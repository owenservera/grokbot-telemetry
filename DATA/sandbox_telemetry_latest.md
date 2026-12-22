# sandbox_telemetry_parse — 2026-12-22 03:45:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7201030 lines=15615
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7027 |
| `process_role_sample` | 7027 |
| `store_fuse_start` | 1549 |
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
| `chromeBrowserPssKb` | {'int': 7027} |
| `chromeGpuPssKb` | {'int': 7027} |
| `chromeOtherPssKb` | {'int': 7027} |
| `chromeProcesses` | {'int': 7027} |
| `chromeProfiles` | {'int': 7027} |
| `chromeRendererMaxPssKb` | {'int': 7027} |
| `chromeRendererPssKb` | {'int': 7027} |
| `chromeRenderers` | {'int': 7027} |
| `chromeTabs` | {'int': 7027} |
| `chromeTabsProbedProfiles` | {'int': 7027} |
| `chromeUtilityPssKb` | {'int': 7027} |
| `desktopPssKb` | {'int': 7027} |
| `hostPssKb` | {'int': 7027} |
| `kind` | {'str': 7027} |
| `memAvailableKb` | {'int': 7027} |
| `memTotalKb` | {'int': 7027} |
| `otherPssKb` | {'int': 7027} |
| `processes` | {'int': 7027} |
| `pssFallbackProcesses` | {'int': 7027} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7027} |
| `boundedLogPssKb` | {'int': 7027} |
| `boxNodeOtherPssKb` | {'int': 7027} |
| `cookiePersistPssKb` | {'int': 7027} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7027} |
| `execDaemonWindowProcesses` | {'int': 7027} |
| `execDaemonWindowPssKb` | {'int': 7027} |
| `kind` | {'str': 7027} |
| `playwrightServerPssKb` | {'int': 7027} |
| `playwrightWorkerPssKb` | {'int': 7027} |
| `sandHostPssKb` | {'int': 7027} |
| `sessionSyncPssKb` | {'int': 7027} |
| `supervisorPssKb` | {'int': 7027} |
| `uaGovernorPssKb` | {'int': 7027} |
| `unrecognizedNodeProcesses` | {'int': 7027} |
| `unrecognizedNodePssKb` | {'int': 7027} |
| `webBotAuthPssKb` | {'int': 7027} |
| `windowRouterPssKb` | {'int': 7027} |
| `xfcePanelPssKb` | {'int': 7027} |
| `xvfbPssKb` | {'int': 7027} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1549} |
| `kind` | {'str': 1549} |
| `source` | {'str': 1549} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7027 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
