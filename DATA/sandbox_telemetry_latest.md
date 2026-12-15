# sandbox_telemetry_parse — 2026-12-15 07:40:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2382474 lines=5230
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2325 |
| `process_role_sample` | 2325 |
| `store_fuse_start` | 572 |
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
| `chromeBrowserPssKb` | {'int': 2325} |
| `chromeGpuPssKb` | {'int': 2325} |
| `chromeOtherPssKb` | {'int': 2325} |
| `chromeProcesses` | {'int': 2325} |
| `chromeProfiles` | {'int': 2325} |
| `chromeRendererMaxPssKb` | {'int': 2325} |
| `chromeRendererPssKb` | {'int': 2325} |
| `chromeRenderers` | {'int': 2325} |
| `chromeTabs` | {'int': 2325} |
| `chromeTabsProbedProfiles` | {'int': 2325} |
| `chromeUtilityPssKb` | {'int': 2325} |
| `desktopPssKb` | {'int': 2325} |
| `hostPssKb` | {'int': 2325} |
| `kind` | {'str': 2325} |
| `memAvailableKb` | {'int': 2325} |
| `memTotalKb` | {'int': 2325} |
| `otherPssKb` | {'int': 2325} |
| `processes` | {'int': 2325} |
| `pssFallbackProcesses` | {'int': 2325} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2325} |
| `boundedLogPssKb` | {'int': 2325} |
| `boxNodeOtherPssKb` | {'int': 2325} |
| `cookiePersistPssKb` | {'int': 2325} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2325} |
| `execDaemonWindowProcesses` | {'int': 2325} |
| `execDaemonWindowPssKb` | {'int': 2325} |
| `kind` | {'str': 2325} |
| `playwrightServerPssKb` | {'int': 2325} |
| `playwrightWorkerPssKb` | {'int': 2325} |
| `sandHostPssKb` | {'int': 2325} |
| `sessionSyncPssKb` | {'int': 2325} |
| `supervisorPssKb` | {'int': 2325} |
| `uaGovernorPssKb` | {'int': 2325} |
| `unrecognizedNodeProcesses` | {'int': 2325} |
| `unrecognizedNodePssKb` | {'int': 2325} |
| `webBotAuthPssKb` | {'int': 2325} |
| `windowRouterPssKb` | {'int': 2325} |
| `xfcePanelPssKb` | {'int': 2325} |
| `xvfbPssKb` | {'int': 2325} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 572} |
| `kind` | {'str': 572} |
| `source` | {'str': 572} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2325 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
