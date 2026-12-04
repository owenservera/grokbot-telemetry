# sandbox_telemetry_parse — 2026-12-04 12:44:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=883339 lines=1963
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1951 |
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
| `chromeBrowserPssKb` | {'int': 1951} |
| `chromeGpuPssKb` | {'int': 1951} |
| `chromeOtherPssKb` | {'int': 1951} |
| `chromeProcesses` | {'int': 1951} |
| `chromeProfiles` | {'int': 1951} |
| `chromeRendererMaxPssKb` | {'int': 1951} |
| `chromeRendererPssKb` | {'int': 1951} |
| `chromeRenderers` | {'int': 1951} |
| `chromeTabs` | {'int': 1951} |
| `chromeTabsProbedProfiles` | {'int': 1951} |
| `chromeUtilityPssKb` | {'int': 1951} |
| `desktopPssKb` | {'int': 1951} |
| `hostPssKb` | {'int': 1951} |
| `kind` | {'str': 1951} |
| `memAvailableKb` | {'int': 1951} |
| `memTotalKb` | {'int': 1951} |
| `otherPssKb` | {'int': 1951} |
| `processes` | {'int': 1951} |
| `pssFallbackProcesses` | {'int': 1951} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
