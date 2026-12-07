# sandbox_telemetry_parse — 2026-12-07 01:27:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2026302 lines=4490
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4478 |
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
| `chromeBrowserPssKb` | {'int': 4478} |
| `chromeGpuPssKb` | {'int': 4478} |
| `chromeOtherPssKb` | {'int': 4478} |
| `chromeProcesses` | {'int': 4478} |
| `chromeProfiles` | {'int': 4478} |
| `chromeRendererMaxPssKb` | {'int': 4478} |
| `chromeRendererPssKb` | {'int': 4478} |
| `chromeRenderers` | {'int': 4478} |
| `chromeTabs` | {'int': 4478} |
| `chromeTabsProbedProfiles` | {'int': 4478} |
| `chromeUtilityPssKb` | {'int': 4478} |
| `desktopPssKb` | {'int': 4478} |
| `hostPssKb` | {'int': 4478} |
| `kind` | {'str': 4478} |
| `memAvailableKb` | {'int': 4478} |
| `memTotalKb` | {'int': 4478} |
| `otherPssKb` | {'int': 4478} |
| `processes` | {'int': 4478} |
| `pssFallbackProcesses` | {'int': 4478} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
