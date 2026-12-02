# sandbox_telemetry_parse — 2026-12-02 09:54:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2720186 lines=6021
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6011 |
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
| `chromeBrowserPssKb` | {'int': 6011} |
| `chromeGpuPssKb` | {'int': 6011} |
| `chromeOtherPssKb` | {'int': 6011} |
| `chromeProcesses` | {'int': 6011} |
| `chromeProfiles` | {'int': 6011} |
| `chromeRendererMaxPssKb` | {'int': 6011} |
| `chromeRendererPssKb` | {'int': 6011} |
| `chromeRenderers` | {'int': 6011} |
| `chromeTabs` | {'int': 6011} |
| `chromeTabsProbedProfiles` | {'int': 6011} |
| `chromeUtilityPssKb` | {'int': 6011} |
| `desktopPssKb` | {'int': 6011} |
| `hostPssKb` | {'int': 6011} |
| `kind` | {'str': 6011} |
| `memAvailableKb` | {'int': 6011} |
| `memTotalKb` | {'int': 6011} |
| `otherPssKb` | {'int': 6011} |
| `processes` | {'int': 6011} |
| `pssFallbackProcesses` | {'int': 6011} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
