# sandbox_telemetry_parse — 2026-12-02 01:28:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2553341 lines=5652
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5642 |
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
| `chromeBrowserPssKb` | {'int': 5642} |
| `chromeGpuPssKb` | {'int': 5642} |
| `chromeOtherPssKb` | {'int': 5642} |
| `chromeProcesses` | {'int': 5642} |
| `chromeProfiles` | {'int': 5642} |
| `chromeRendererMaxPssKb` | {'int': 5642} |
| `chromeRendererPssKb` | {'int': 5642} |
| `chromeRenderers` | {'int': 5642} |
| `chromeTabs` | {'int': 5642} |
| `chromeTabsProbedProfiles` | {'int': 5642} |
| `chromeUtilityPssKb` | {'int': 5642} |
| `desktopPssKb` | {'int': 5642} |
| `hostPssKb` | {'int': 5642} |
| `kind` | {'str': 5642} |
| `memAvailableKb` | {'int': 5642} |
| `memTotalKb` | {'int': 5642} |
| `otherPssKb` | {'int': 5642} |
| `processes` | {'int': 5642} |
| `pssFallbackProcesses` | {'int': 5642} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
