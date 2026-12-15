# sandbox_telemetry_parse — 2026-12-15 16:50:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2771559 lines=6082
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2703 |
| `process_role_sample` | 2703 |
| `store_fuse_start` | 666 |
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
| `chromeBrowserPssKb` | {'int': 2703} |
| `chromeGpuPssKb` | {'int': 2703} |
| `chromeOtherPssKb` | {'int': 2703} |
| `chromeProcesses` | {'int': 2703} |
| `chromeProfiles` | {'int': 2703} |
| `chromeRendererMaxPssKb` | {'int': 2703} |
| `chromeRendererPssKb` | {'int': 2703} |
| `chromeRenderers` | {'int': 2703} |
| `chromeTabs` | {'int': 2703} |
| `chromeTabsProbedProfiles` | {'int': 2703} |
| `chromeUtilityPssKb` | {'int': 2703} |
| `desktopPssKb` | {'int': 2703} |
| `hostPssKb` | {'int': 2703} |
| `kind` | {'str': 2703} |
| `memAvailableKb` | {'int': 2703} |
| `memTotalKb` | {'int': 2703} |
| `otherPssKb` | {'int': 2703} |
| `processes` | {'int': 2703} |
| `pssFallbackProcesses` | {'int': 2703} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2703} |
| `boundedLogPssKb` | {'int': 2703} |
| `boxNodeOtherPssKb` | {'int': 2703} |
| `cookiePersistPssKb` | {'int': 2703} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2703} |
| `execDaemonWindowProcesses` | {'int': 2703} |
| `execDaemonWindowPssKb` | {'int': 2703} |
| `kind` | {'str': 2703} |
| `playwrightServerPssKb` | {'int': 2703} |
| `playwrightWorkerPssKb` | {'int': 2703} |
| `sandHostPssKb` | {'int': 2703} |
| `sessionSyncPssKb` | {'int': 2703} |
| `supervisorPssKb` | {'int': 2703} |
| `uaGovernorPssKb` | {'int': 2703} |
| `unrecognizedNodeProcesses` | {'int': 2703} |
| `unrecognizedNodePssKb` | {'int': 2703} |
| `webBotAuthPssKb` | {'int': 2703} |
| `windowRouterPssKb` | {'int': 2703} |
| `xfcePanelPssKb` | {'int': 2703} |
| `xvfbPssKb` | {'int': 2703} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 666} |
| `kind` | {'str': 666} |
| `source` | {'str': 666} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2703 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
