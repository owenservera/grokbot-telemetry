# sandbox_telemetry_parse — 2026-12-15 07:24:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2371054 lines=5204
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2314 |
| `process_role_sample` | 2314 |
| `store_fuse_start` | 568 |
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
| `chromeBrowserPssKb` | {'int': 2314} |
| `chromeGpuPssKb` | {'int': 2314} |
| `chromeOtherPssKb` | {'int': 2314} |
| `chromeProcesses` | {'int': 2314} |
| `chromeProfiles` | {'int': 2314} |
| `chromeRendererMaxPssKb` | {'int': 2314} |
| `chromeRendererPssKb` | {'int': 2314} |
| `chromeRenderers` | {'int': 2314} |
| `chromeTabs` | {'int': 2314} |
| `chromeTabsProbedProfiles` | {'int': 2314} |
| `chromeUtilityPssKb` | {'int': 2314} |
| `desktopPssKb` | {'int': 2314} |
| `hostPssKb` | {'int': 2314} |
| `kind` | {'str': 2314} |
| `memAvailableKb` | {'int': 2314} |
| `memTotalKb` | {'int': 2314} |
| `otherPssKb` | {'int': 2314} |
| `processes` | {'int': 2314} |
| `pssFallbackProcesses` | {'int': 2314} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2314} |
| `boundedLogPssKb` | {'int': 2314} |
| `boxNodeOtherPssKb` | {'int': 2314} |
| `cookiePersistPssKb` | {'int': 2314} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2314} |
| `execDaemonWindowProcesses` | {'int': 2314} |
| `execDaemonWindowPssKb` | {'int': 2314} |
| `kind` | {'str': 2314} |
| `playwrightServerPssKb` | {'int': 2314} |
| `playwrightWorkerPssKb` | {'int': 2314} |
| `sandHostPssKb` | {'int': 2314} |
| `sessionSyncPssKb` | {'int': 2314} |
| `supervisorPssKb` | {'int': 2314} |
| `uaGovernorPssKb` | {'int': 2314} |
| `unrecognizedNodeProcesses` | {'int': 2314} |
| `unrecognizedNodePssKb` | {'int': 2314} |
| `webBotAuthPssKb` | {'int': 2314} |
| `windowRouterPssKb` | {'int': 2314} |
| `xfcePanelPssKb` | {'int': 2314} |
| `xvfbPssKb` | {'int': 2314} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 568} |
| `kind` | {'str': 568} |
| `source` | {'str': 568} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2314 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
