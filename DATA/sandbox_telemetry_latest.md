# sandbox_telemetry_parse — 2026-12-17 20:04:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5077419 lines=11025
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4950 |
| `process_role_sample` | 4950 |
| `store_fuse_start` | 1115 |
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
| `chromeBrowserPssKb` | {'int': 4950} |
| `chromeGpuPssKb` | {'int': 4950} |
| `chromeOtherPssKb` | {'int': 4950} |
| `chromeProcesses` | {'int': 4950} |
| `chromeProfiles` | {'int': 4950} |
| `chromeRendererMaxPssKb` | {'int': 4950} |
| `chromeRendererPssKb` | {'int': 4950} |
| `chromeRenderers` | {'int': 4950} |
| `chromeTabs` | {'int': 4950} |
| `chromeTabsProbedProfiles` | {'int': 4950} |
| `chromeUtilityPssKb` | {'int': 4950} |
| `desktopPssKb` | {'int': 4950} |
| `hostPssKb` | {'int': 4950} |
| `kind` | {'str': 4950} |
| `memAvailableKb` | {'int': 4950} |
| `memTotalKb` | {'int': 4950} |
| `otherPssKb` | {'int': 4950} |
| `processes` | {'int': 4950} |
| `pssFallbackProcesses` | {'int': 4950} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4950} |
| `boundedLogPssKb` | {'int': 4950} |
| `boxNodeOtherPssKb` | {'int': 4950} |
| `cookiePersistPssKb` | {'int': 4950} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4950} |
| `execDaemonWindowProcesses` | {'int': 4950} |
| `execDaemonWindowPssKb` | {'int': 4950} |
| `kind` | {'str': 4950} |
| `playwrightServerPssKb` | {'int': 4950} |
| `playwrightWorkerPssKb` | {'int': 4950} |
| `sandHostPssKb` | {'int': 4950} |
| `sessionSyncPssKb` | {'int': 4950} |
| `supervisorPssKb` | {'int': 4950} |
| `uaGovernorPssKb` | {'int': 4950} |
| `unrecognizedNodeProcesses` | {'int': 4950} |
| `unrecognizedNodePssKb` | {'int': 4950} |
| `webBotAuthPssKb` | {'int': 4950} |
| `windowRouterPssKb` | {'int': 4950} |
| `xfcePanelPssKb` | {'int': 4950} |
| `xvfbPssKb` | {'int': 4950} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1115} |
| `kind` | {'str': 1115} |
| `source` | {'str': 1115} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4950 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
