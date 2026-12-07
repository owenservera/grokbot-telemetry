# sandbox_telemetry_parse — 2026-12-07 08:18:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2158521 lines=4782
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4770 |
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
| `chromeBrowserPssKb` | {'int': 4770} |
| `chromeGpuPssKb` | {'int': 4770} |
| `chromeOtherPssKb` | {'int': 4770} |
| `chromeProcesses` | {'int': 4770} |
| `chromeProfiles` | {'int': 4770} |
| `chromeRendererMaxPssKb` | {'int': 4770} |
| `chromeRendererPssKb` | {'int': 4770} |
| `chromeRenderers` | {'int': 4770} |
| `chromeTabs` | {'int': 4770} |
| `chromeTabsProbedProfiles` | {'int': 4770} |
| `chromeUtilityPssKb` | {'int': 4770} |
| `desktopPssKb` | {'int': 4770} |
| `hostPssKb` | {'int': 4770} |
| `kind` | {'str': 4770} |
| `memAvailableKb` | {'int': 4770} |
| `memTotalKb` | {'int': 4770} |
| `otherPssKb` | {'int': 4770} |
| `processes` | {'int': 4770} |
| `pssFallbackProcesses` | {'int': 4770} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
