# sandbox_telemetry_parse — 2026-12-07 21:01:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2421659 lines=5363
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5351 |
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
| `chromeBrowserPssKb` | {'int': 5351} |
| `chromeGpuPssKb` | {'int': 5351} |
| `chromeOtherPssKb` | {'int': 5351} |
| `chromeProcesses` | {'int': 5351} |
| `chromeProfiles` | {'int': 5351} |
| `chromeRendererMaxPssKb` | {'int': 5351} |
| `chromeRendererPssKb` | {'int': 5351} |
| `chromeRenderers` | {'int': 5351} |
| `chromeTabs` | {'int': 5351} |
| `chromeTabsProbedProfiles` | {'int': 5351} |
| `chromeUtilityPssKb` | {'int': 5351} |
| `desktopPssKb` | {'int': 5351} |
| `hostPssKb` | {'int': 5351} |
| `kind` | {'str': 5351} |
| `memAvailableKb` | {'int': 5351} |
| `memTotalKb` | {'int': 5351} |
| `otherPssKb` | {'int': 5351} |
| `processes` | {'int': 5351} |
| `pssFallbackProcesses` | {'int': 5351} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
