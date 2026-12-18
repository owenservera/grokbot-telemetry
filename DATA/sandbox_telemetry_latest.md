# sandbox_telemetry_parse — 2026-12-18 09:22:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5663457 lines=12285
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5523 |
| `process_role_sample` | 5523 |
| `store_fuse_start` | 1229 |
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
| `chromeBrowserPssKb` | {'int': 5523} |
| `chromeGpuPssKb` | {'int': 5523} |
| `chromeOtherPssKb` | {'int': 5523} |
| `chromeProcesses` | {'int': 5523} |
| `chromeProfiles` | {'int': 5523} |
| `chromeRendererMaxPssKb` | {'int': 5523} |
| `chromeRendererPssKb` | {'int': 5523} |
| `chromeRenderers` | {'int': 5523} |
| `chromeTabs` | {'int': 5523} |
| `chromeTabsProbedProfiles` | {'int': 5523} |
| `chromeUtilityPssKb` | {'int': 5523} |
| `desktopPssKb` | {'int': 5523} |
| `hostPssKb` | {'int': 5523} |
| `kind` | {'str': 5523} |
| `memAvailableKb` | {'int': 5523} |
| `memTotalKb` | {'int': 5523} |
| `otherPssKb` | {'int': 5523} |
| `processes` | {'int': 5523} |
| `pssFallbackProcesses` | {'int': 5523} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5523} |
| `boundedLogPssKb` | {'int': 5523} |
| `boxNodeOtherPssKb` | {'int': 5523} |
| `cookiePersistPssKb` | {'int': 5523} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5523} |
| `execDaemonWindowProcesses` | {'int': 5523} |
| `execDaemonWindowPssKb` | {'int': 5523} |
| `kind` | {'str': 5523} |
| `playwrightServerPssKb` | {'int': 5523} |
| `playwrightWorkerPssKb` | {'int': 5523} |
| `sandHostPssKb` | {'int': 5523} |
| `sessionSyncPssKb` | {'int': 5523} |
| `supervisorPssKb` | {'int': 5523} |
| `uaGovernorPssKb` | {'int': 5523} |
| `unrecognizedNodeProcesses` | {'int': 5523} |
| `unrecognizedNodePssKb` | {'int': 5523} |
| `webBotAuthPssKb` | {'int': 5523} |
| `windowRouterPssKb` | {'int': 5523} |
| `xfcePanelPssKb` | {'int': 5523} |
| `xvfbPssKb` | {'int': 5523} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1229} |
| `kind` | {'str': 1229} |
| `source` | {'str': 1229} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5523 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
