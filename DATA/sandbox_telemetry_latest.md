# sandbox_telemetry_parse — 2026-12-01 07:19:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2214011 lines=4900
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4892 |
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
| `chromeBrowserPssKb` | {'int': 4892} |
| `chromeGpuPssKb` | {'int': 4892} |
| `chromeOtherPssKb` | {'int': 4892} |
| `chromeProcesses` | {'int': 4892} |
| `chromeProfiles` | {'int': 4892} |
| `chromeRendererMaxPssKb` | {'int': 4892} |
| `chromeRendererPssKb` | {'int': 4892} |
| `chromeRenderers` | {'int': 4892} |
| `chromeTabs` | {'int': 4892} |
| `chromeTabsProbedProfiles` | {'int': 4892} |
| `chromeUtilityPssKb` | {'int': 4892} |
| `desktopPssKb` | {'int': 4892} |
| `hostPssKb` | {'int': 4892} |
| `kind` | {'str': 4892} |
| `memAvailableKb` | {'int': 4892} |
| `memTotalKb` | {'int': 4892} |
| `otherPssKb` | {'int': 4892} |
| `processes` | {'int': 4892} |
| `pssFallbackProcesses` | {'int': 4892} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
