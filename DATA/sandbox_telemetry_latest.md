# sandbox_telemetry_parse — 2026-12-02 10:45:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2738730 lines=6062
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6052 |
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
| `chromeBrowserPssKb` | {'int': 6052} |
| `chromeGpuPssKb` | {'int': 6052} |
| `chromeOtherPssKb` | {'int': 6052} |
| `chromeProcesses` | {'int': 6052} |
| `chromeProfiles` | {'int': 6052} |
| `chromeRendererMaxPssKb` | {'int': 6052} |
| `chromeRendererPssKb` | {'int': 6052} |
| `chromeRenderers` | {'int': 6052} |
| `chromeTabs` | {'int': 6052} |
| `chromeTabsProbedProfiles` | {'int': 6052} |
| `chromeUtilityPssKb` | {'int': 6052} |
| `desktopPssKb` | {'int': 6052} |
| `hostPssKb` | {'int': 6052} |
| `kind` | {'str': 6052} |
| `memAvailableKb` | {'int': 6052} |
| `memTotalKb` | {'int': 6052} |
| `otherPssKb` | {'int': 6052} |
| `processes` | {'int': 6052} |
| `pssFallbackProcesses` | {'int': 6052} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
