# sandbox_telemetry_parse — 2026-12-19 03:26:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6425254 lines=13939
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6268 |
| `process_role_sample` | 6268 |
| `store_fuse_start` | 1393 |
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
| `chromeBrowserPssKb` | {'int': 6268} |
| `chromeGpuPssKb` | {'int': 6268} |
| `chromeOtherPssKb` | {'int': 6268} |
| `chromeProcesses` | {'int': 6268} |
| `chromeProfiles` | {'int': 6268} |
| `chromeRendererMaxPssKb` | {'int': 6268} |
| `chromeRendererPssKb` | {'int': 6268} |
| `chromeRenderers` | {'int': 6268} |
| `chromeTabs` | {'int': 6268} |
| `chromeTabsProbedProfiles` | {'int': 6268} |
| `chromeUtilityPssKb` | {'int': 6268} |
| `desktopPssKb` | {'int': 6268} |
| `hostPssKb` | {'int': 6268} |
| `kind` | {'str': 6268} |
| `memAvailableKb` | {'int': 6268} |
| `memTotalKb` | {'int': 6268} |
| `otherPssKb` | {'int': 6268} |
| `processes` | {'int': 6268} |
| `pssFallbackProcesses` | {'int': 6268} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6268} |
| `boundedLogPssKb` | {'int': 6268} |
| `boxNodeOtherPssKb` | {'int': 6268} |
| `cookiePersistPssKb` | {'int': 6268} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6268} |
| `execDaemonWindowProcesses` | {'int': 6268} |
| `execDaemonWindowPssKb` | {'int': 6268} |
| `kind` | {'str': 6268} |
| `playwrightServerPssKb` | {'int': 6268} |
| `playwrightWorkerPssKb` | {'int': 6268} |
| `sandHostPssKb` | {'int': 6268} |
| `sessionSyncPssKb` | {'int': 6268} |
| `supervisorPssKb` | {'int': 6268} |
| `uaGovernorPssKb` | {'int': 6268} |
| `unrecognizedNodeProcesses` | {'int': 6268} |
| `unrecognizedNodePssKb` | {'int': 6268} |
| `webBotAuthPssKb` | {'int': 6268} |
| `windowRouterPssKb` | {'int': 6268} |
| `xfcePanelPssKb` | {'int': 6268} |
| `xvfbPssKb` | {'int': 6268} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1393} |
| `kind` | {'str': 1393} |
| `source` | {'str': 1393} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6268 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
