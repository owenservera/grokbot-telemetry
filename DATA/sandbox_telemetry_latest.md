# sandbox_telemetry_parse — 2026-12-18 05:16:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5483679 lines=11896
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5347 |
| `process_role_sample` | 5347 |
| `store_fuse_start` | 1192 |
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
| `chromeBrowserPssKb` | {'int': 5347} |
| `chromeGpuPssKb` | {'int': 5347} |
| `chromeOtherPssKb` | {'int': 5347} |
| `chromeProcesses` | {'int': 5347} |
| `chromeProfiles` | {'int': 5347} |
| `chromeRendererMaxPssKb` | {'int': 5347} |
| `chromeRendererPssKb` | {'int': 5347} |
| `chromeRenderers` | {'int': 5347} |
| `chromeTabs` | {'int': 5347} |
| `chromeTabsProbedProfiles` | {'int': 5347} |
| `chromeUtilityPssKb` | {'int': 5347} |
| `desktopPssKb` | {'int': 5347} |
| `hostPssKb` | {'int': 5347} |
| `kind` | {'str': 5347} |
| `memAvailableKb` | {'int': 5347} |
| `memTotalKb` | {'int': 5347} |
| `otherPssKb` | {'int': 5347} |
| `processes` | {'int': 5347} |
| `pssFallbackProcesses` | {'int': 5347} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5347} |
| `boundedLogPssKb` | {'int': 5347} |
| `boxNodeOtherPssKb` | {'int': 5347} |
| `cookiePersistPssKb` | {'int': 5347} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5347} |
| `execDaemonWindowProcesses` | {'int': 5347} |
| `execDaemonWindowPssKb` | {'int': 5347} |
| `kind` | {'str': 5347} |
| `playwrightServerPssKb` | {'int': 5347} |
| `playwrightWorkerPssKb` | {'int': 5347} |
| `sandHostPssKb` | {'int': 5347} |
| `sessionSyncPssKb` | {'int': 5347} |
| `supervisorPssKb` | {'int': 5347} |
| `uaGovernorPssKb` | {'int': 5347} |
| `unrecognizedNodeProcesses` | {'int': 5347} |
| `unrecognizedNodePssKb` | {'int': 5347} |
| `webBotAuthPssKb` | {'int': 5347} |
| `windowRouterPssKb` | {'int': 5347} |
| `xfcePanelPssKb` | {'int': 5347} |
| `xvfbPssKb` | {'int': 5347} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1192} |
| `kind` | {'str': 1192} |
| `source` | {'str': 1192} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5347 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
