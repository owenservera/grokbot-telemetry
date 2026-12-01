# sandbox_telemetry_parse — 2026-12-02 00:21:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2532999 lines=5607
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5597 |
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
| `chromeBrowserPssKb` | {'int': 5597} |
| `chromeGpuPssKb` | {'int': 5597} |
| `chromeOtherPssKb` | {'int': 5597} |
| `chromeProcesses` | {'int': 5597} |
| `chromeProfiles` | {'int': 5597} |
| `chromeRendererMaxPssKb` | {'int': 5597} |
| `chromeRendererPssKb` | {'int': 5597} |
| `chromeRenderers` | {'int': 5597} |
| `chromeTabs` | {'int': 5597} |
| `chromeTabsProbedProfiles` | {'int': 5597} |
| `chromeUtilityPssKb` | {'int': 5597} |
| `desktopPssKb` | {'int': 5597} |
| `hostPssKb` | {'int': 5597} |
| `kind` | {'str': 5597} |
| `memAvailableKb` | {'int': 5597} |
| `memTotalKb` | {'int': 5597} |
| `otherPssKb` | {'int': 5597} |
| `processes` | {'int': 5597} |
| `pssFallbackProcesses` | {'int': 5597} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
