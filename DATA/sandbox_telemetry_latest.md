# sandbox_telemetry_parse — 2026-12-16 04:29:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3284139 lines=7186
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3202 |
| `process_role_sample` | 3202 |
| `store_fuse_start` | 772 |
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
| `chromeBrowserPssKb` | {'int': 3202} |
| `chromeGpuPssKb` | {'int': 3202} |
| `chromeOtherPssKb` | {'int': 3202} |
| `chromeProcesses` | {'int': 3202} |
| `chromeProfiles` | {'int': 3202} |
| `chromeRendererMaxPssKb` | {'int': 3202} |
| `chromeRendererPssKb` | {'int': 3202} |
| `chromeRenderers` | {'int': 3202} |
| `chromeTabs` | {'int': 3202} |
| `chromeTabsProbedProfiles` | {'int': 3202} |
| `chromeUtilityPssKb` | {'int': 3202} |
| `desktopPssKb` | {'int': 3202} |
| `hostPssKb` | {'int': 3202} |
| `kind` | {'str': 3202} |
| `memAvailableKb` | {'int': 3202} |
| `memTotalKb` | {'int': 3202} |
| `otherPssKb` | {'int': 3202} |
| `processes` | {'int': 3202} |
| `pssFallbackProcesses` | {'int': 3202} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3202} |
| `boundedLogPssKb` | {'int': 3202} |
| `boxNodeOtherPssKb` | {'int': 3202} |
| `cookiePersistPssKb` | {'int': 3202} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3202} |
| `execDaemonWindowProcesses` | {'int': 3202} |
| `execDaemonWindowPssKb` | {'int': 3202} |
| `kind` | {'str': 3202} |
| `playwrightServerPssKb` | {'int': 3202} |
| `playwrightWorkerPssKb` | {'int': 3202} |
| `sandHostPssKb` | {'int': 3202} |
| `sessionSyncPssKb` | {'int': 3202} |
| `supervisorPssKb` | {'int': 3202} |
| `uaGovernorPssKb` | {'int': 3202} |
| `unrecognizedNodeProcesses` | {'int': 3202} |
| `unrecognizedNodePssKb` | {'int': 3202} |
| `webBotAuthPssKb` | {'int': 3202} |
| `windowRouterPssKb` | {'int': 3202} |
| `xfcePanelPssKb` | {'int': 3202} |
| `xvfbPssKb` | {'int': 3202} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 772} |
| `kind` | {'str': 772} |
| `source` | {'str': 772} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3202 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
