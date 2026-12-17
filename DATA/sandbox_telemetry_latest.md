# sandbox_telemetry_parse — 2026-12-17 11:55:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4713572 lines=10237
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4596 |
| `process_role_sample` | 4596 |
| `store_fuse_start` | 1035 |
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
| `chromeBrowserPssKb` | {'int': 4596} |
| `chromeGpuPssKb` | {'int': 4596} |
| `chromeOtherPssKb` | {'int': 4596} |
| `chromeProcesses` | {'int': 4596} |
| `chromeProfiles` | {'int': 4596} |
| `chromeRendererMaxPssKb` | {'int': 4596} |
| `chromeRendererPssKb` | {'int': 4596} |
| `chromeRenderers` | {'int': 4596} |
| `chromeTabs` | {'int': 4596} |
| `chromeTabsProbedProfiles` | {'int': 4596} |
| `chromeUtilityPssKb` | {'int': 4596} |
| `desktopPssKb` | {'int': 4596} |
| `hostPssKb` | {'int': 4596} |
| `kind` | {'str': 4596} |
| `memAvailableKb` | {'int': 4596} |
| `memTotalKb` | {'int': 4596} |
| `otherPssKb` | {'int': 4596} |
| `processes` | {'int': 4596} |
| `pssFallbackProcesses` | {'int': 4596} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4596} |
| `boundedLogPssKb` | {'int': 4596} |
| `boxNodeOtherPssKb` | {'int': 4596} |
| `cookiePersistPssKb` | {'int': 4596} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4596} |
| `execDaemonWindowProcesses` | {'int': 4596} |
| `execDaemonWindowPssKb` | {'int': 4596} |
| `kind` | {'str': 4596} |
| `playwrightServerPssKb` | {'int': 4596} |
| `playwrightWorkerPssKb` | {'int': 4596} |
| `sandHostPssKb` | {'int': 4596} |
| `sessionSyncPssKb` | {'int': 4596} |
| `supervisorPssKb` | {'int': 4596} |
| `uaGovernorPssKb` | {'int': 4596} |
| `unrecognizedNodeProcesses` | {'int': 4596} |
| `unrecognizedNodePssKb` | {'int': 4596} |
| `webBotAuthPssKb` | {'int': 4596} |
| `windowRouterPssKb` | {'int': 4596} |
| `xfcePanelPssKb` | {'int': 4596} |
| `xvfbPssKb` | {'int': 4596} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1035} |
| `kind` | {'str': 1035} |
| `source` | {'str': 1035} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4596 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
