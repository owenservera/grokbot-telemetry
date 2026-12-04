# sandbox_telemetry_parse — 2026-12-04 19:37:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1023084 lines=2272
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2260 |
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
| `chromeBrowserPssKb` | {'int': 2260} |
| `chromeGpuPssKb` | {'int': 2260} |
| `chromeOtherPssKb` | {'int': 2260} |
| `chromeProcesses` | {'int': 2260} |
| `chromeProfiles` | {'int': 2260} |
| `chromeRendererMaxPssKb` | {'int': 2260} |
| `chromeRendererPssKb` | {'int': 2260} |
| `chromeRenderers` | {'int': 2260} |
| `chromeTabs` | {'int': 2260} |
| `chromeTabsProbedProfiles` | {'int': 2260} |
| `chromeUtilityPssKb` | {'int': 2260} |
| `desktopPssKb` | {'int': 2260} |
| `hostPssKb` | {'int': 2260} |
| `kind` | {'str': 2260} |
| `memAvailableKb` | {'int': 2260} |
| `memTotalKb` | {'int': 2260} |
| `otherPssKb` | {'int': 2260} |
| `processes` | {'int': 2260} |
| `pssFallbackProcesses` | {'int': 2260} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
