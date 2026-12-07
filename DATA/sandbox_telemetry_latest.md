# sandbox_telemetry_parse — 2026-12-07 18:53:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2383154 lines=5278
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5266 |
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
| `chromeBrowserPssKb` | {'int': 5266} |
| `chromeGpuPssKb` | {'int': 5266} |
| `chromeOtherPssKb` | {'int': 5266} |
| `chromeProcesses` | {'int': 5266} |
| `chromeProfiles` | {'int': 5266} |
| `chromeRendererMaxPssKb` | {'int': 5266} |
| `chromeRendererPssKb` | {'int': 5266} |
| `chromeRenderers` | {'int': 5266} |
| `chromeTabs` | {'int': 5266} |
| `chromeTabsProbedProfiles` | {'int': 5266} |
| `chromeUtilityPssKb` | {'int': 5266} |
| `desktopPssKb` | {'int': 5266} |
| `hostPssKb` | {'int': 5266} |
| `kind` | {'str': 5266} |
| `memAvailableKb` | {'int': 5266} |
| `memTotalKb` | {'int': 5266} |
| `otherPssKb` | {'int': 5266} |
| `processes` | {'int': 5266} |
| `pssFallbackProcesses` | {'int': 5266} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
