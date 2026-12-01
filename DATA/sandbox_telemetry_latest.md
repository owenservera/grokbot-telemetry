# sandbox_telemetry_parse — 2026-12-01 14:56:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2361425 lines=5226
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5218 |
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
| `chromeBrowserPssKb` | {'int': 5218} |
| `chromeGpuPssKb` | {'int': 5218} |
| `chromeOtherPssKb` | {'int': 5218} |
| `chromeProcesses` | {'int': 5218} |
| `chromeProfiles` | {'int': 5218} |
| `chromeRendererMaxPssKb` | {'int': 5218} |
| `chromeRendererPssKb` | {'int': 5218} |
| `chromeRenderers` | {'int': 5218} |
| `chromeTabs` | {'int': 5218} |
| `chromeTabsProbedProfiles` | {'int': 5218} |
| `chromeUtilityPssKb` | {'int': 5218} |
| `desktopPssKb` | {'int': 5218} |
| `hostPssKb` | {'int': 5218} |
| `kind` | {'str': 5218} |
| `memAvailableKb` | {'int': 5218} |
| `memTotalKb` | {'int': 5218} |
| `otherPssKb` | {'int': 5218} |
| `processes` | {'int': 5218} |
| `pssFallbackProcesses` | {'int': 5218} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
