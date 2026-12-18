# sandbox_telemetry_parse — 2026-12-18 06:10:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5526525 lines=11988
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5389 |
| `process_role_sample` | 5389 |
| `store_fuse_start` | 1200 |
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
| `chromeBrowserPssKb` | {'int': 5389} |
| `chromeGpuPssKb` | {'int': 5389} |
| `chromeOtherPssKb` | {'int': 5389} |
| `chromeProcesses` | {'int': 5389} |
| `chromeProfiles` | {'int': 5389} |
| `chromeRendererMaxPssKb` | {'int': 5389} |
| `chromeRendererPssKb` | {'int': 5389} |
| `chromeRenderers` | {'int': 5389} |
| `chromeTabs` | {'int': 5389} |
| `chromeTabsProbedProfiles` | {'int': 5389} |
| `chromeUtilityPssKb` | {'int': 5389} |
| `desktopPssKb` | {'int': 5389} |
| `hostPssKb` | {'int': 5389} |
| `kind` | {'str': 5389} |
| `memAvailableKb` | {'int': 5389} |
| `memTotalKb` | {'int': 5389} |
| `otherPssKb` | {'int': 5389} |
| `processes` | {'int': 5389} |
| `pssFallbackProcesses` | {'int': 5389} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5389} |
| `boundedLogPssKb` | {'int': 5389} |
| `boxNodeOtherPssKb` | {'int': 5389} |
| `cookiePersistPssKb` | {'int': 5389} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5389} |
| `execDaemonWindowProcesses` | {'int': 5389} |
| `execDaemonWindowPssKb` | {'int': 5389} |
| `kind` | {'str': 5389} |
| `playwrightServerPssKb` | {'int': 5389} |
| `playwrightWorkerPssKb` | {'int': 5389} |
| `sandHostPssKb` | {'int': 5389} |
| `sessionSyncPssKb` | {'int': 5389} |
| `supervisorPssKb` | {'int': 5389} |
| `uaGovernorPssKb` | {'int': 5389} |
| `unrecognizedNodeProcesses` | {'int': 5389} |
| `unrecognizedNodePssKb` | {'int': 5389} |
| `webBotAuthPssKb` | {'int': 5389} |
| `windowRouterPssKb` | {'int': 5389} |
| `xfcePanelPssKb` | {'int': 5389} |
| `xvfbPssKb` | {'int': 5389} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1200} |
| `kind` | {'str': 1200} |
| `source` | {'str': 1200} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5389 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
