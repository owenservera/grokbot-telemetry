# sandbox_telemetry_parse — 2026-12-15 05:05:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2273353 lines=4989
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2218 |
| `process_role_sample` | 2218 |
| `store_fuse_start` | 545 |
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
| `chromeBrowserPssKb` | {'int': 2218} |
| `chromeGpuPssKb` | {'int': 2218} |
| `chromeOtherPssKb` | {'int': 2218} |
| `chromeProcesses` | {'int': 2218} |
| `chromeProfiles` | {'int': 2218} |
| `chromeRendererMaxPssKb` | {'int': 2218} |
| `chromeRendererPssKb` | {'int': 2218} |
| `chromeRenderers` | {'int': 2218} |
| `chromeTabs` | {'int': 2218} |
| `chromeTabsProbedProfiles` | {'int': 2218} |
| `chromeUtilityPssKb` | {'int': 2218} |
| `desktopPssKb` | {'int': 2218} |
| `hostPssKb` | {'int': 2218} |
| `kind` | {'str': 2218} |
| `memAvailableKb` | {'int': 2218} |
| `memTotalKb` | {'int': 2218} |
| `otherPssKb` | {'int': 2218} |
| `processes` | {'int': 2218} |
| `pssFallbackProcesses` | {'int': 2218} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2218} |
| `boundedLogPssKb` | {'int': 2218} |
| `boxNodeOtherPssKb` | {'int': 2218} |
| `cookiePersistPssKb` | {'int': 2218} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2218} |
| `execDaemonWindowProcesses` | {'int': 2218} |
| `execDaemonWindowPssKb` | {'int': 2218} |
| `kind` | {'str': 2218} |
| `playwrightServerPssKb` | {'int': 2218} |
| `playwrightWorkerPssKb` | {'int': 2218} |
| `sandHostPssKb` | {'int': 2218} |
| `sessionSyncPssKb` | {'int': 2218} |
| `supervisorPssKb` | {'int': 2218} |
| `uaGovernorPssKb` | {'int': 2218} |
| `unrecognizedNodeProcesses` | {'int': 2218} |
| `unrecognizedNodePssKb` | {'int': 2218} |
| `webBotAuthPssKb` | {'int': 2218} |
| `windowRouterPssKb` | {'int': 2218} |
| `xfcePanelPssKb` | {'int': 2218} |
| `xvfbPssKb` | {'int': 2218} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 545} |
| `kind` | {'str': 545} |
| `source` | {'str': 545} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2218 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
