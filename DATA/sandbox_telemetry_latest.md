# sandbox_telemetry_parse — 2026-12-18 07:50:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5597112 lines=12142
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5458 |
| `process_role_sample` | 5458 |
| `store_fuse_start` | 1216 |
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
| `chromeBrowserPssKb` | {'int': 5458} |
| `chromeGpuPssKb` | {'int': 5458} |
| `chromeOtherPssKb` | {'int': 5458} |
| `chromeProcesses` | {'int': 5458} |
| `chromeProfiles` | {'int': 5458} |
| `chromeRendererMaxPssKb` | {'int': 5458} |
| `chromeRendererPssKb` | {'int': 5458} |
| `chromeRenderers` | {'int': 5458} |
| `chromeTabs` | {'int': 5458} |
| `chromeTabsProbedProfiles` | {'int': 5458} |
| `chromeUtilityPssKb` | {'int': 5458} |
| `desktopPssKb` | {'int': 5458} |
| `hostPssKb` | {'int': 5458} |
| `kind` | {'str': 5458} |
| `memAvailableKb` | {'int': 5458} |
| `memTotalKb` | {'int': 5458} |
| `otherPssKb` | {'int': 5458} |
| `processes` | {'int': 5458} |
| `pssFallbackProcesses` | {'int': 5458} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5458} |
| `boundedLogPssKb` | {'int': 5458} |
| `boxNodeOtherPssKb` | {'int': 5458} |
| `cookiePersistPssKb` | {'int': 5458} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5458} |
| `execDaemonWindowProcesses` | {'int': 5458} |
| `execDaemonWindowPssKb` | {'int': 5458} |
| `kind` | {'str': 5458} |
| `playwrightServerPssKb` | {'int': 5458} |
| `playwrightWorkerPssKb` | {'int': 5458} |
| `sandHostPssKb` | {'int': 5458} |
| `sessionSyncPssKb` | {'int': 5458} |
| `supervisorPssKb` | {'int': 5458} |
| `uaGovernorPssKb` | {'int': 5458} |
| `unrecognizedNodeProcesses` | {'int': 5458} |
| `unrecognizedNodePssKb` | {'int': 5458} |
| `webBotAuthPssKb` | {'int': 5458} |
| `windowRouterPssKb` | {'int': 5458} |
| `xfcePanelPssKb` | {'int': 5458} |
| `xvfbPssKb` | {'int': 5458} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1216} |
| `kind` | {'str': 1216} |
| `source` | {'str': 1216} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5458 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
