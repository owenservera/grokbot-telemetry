# sandbox_telemetry_parse — 2026-12-04 20:18:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1037562 lines=2304
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2292 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2292} |
| `chromeGpuPssKb` | {'int': 2292} |
| `chromeOtherPssKb` | {'int': 2292} |
| `chromeProcesses` | {'int': 2292} |
| `chromeProfiles` | {'int': 2292} |
| `chromeRendererMaxPssKb` | {'int': 2292} |
| `chromeRendererPssKb` | {'int': 2292} |
| `chromeRenderers` | {'int': 2292} |
| `chromeTabs` | {'int': 2292} |
| `chromeTabsProbedProfiles` | {'int': 2292} |
| `chromeUtilityPssKb` | {'int': 2292} |
| `desktopPssKb` | {'int': 2292} |
| `hostPssKb` | {'int': 2292} |
| `kind` | {'str': 2292} |
| `memAvailableKb` | {'int': 2292} |
| `memTotalKb` | {'int': 2292} |
| `otherPssKb` | {'int': 2292} |
| `processes` | {'int': 2292} |
| `pssFallbackProcesses` | {'int': 2292} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
