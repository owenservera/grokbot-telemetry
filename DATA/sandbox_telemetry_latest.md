# sandbox_telemetry_parse — 2026-12-08 17:13:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2844972 lines=6300
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6286 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6286} |
| `chromeGpuPssKb` | {'int': 6286} |
| `chromeOtherPssKb` | {'int': 6286} |
| `chromeProcesses` | {'int': 6286} |
| `chromeProfiles` | {'int': 6286} |
| `chromeRendererMaxPssKb` | {'int': 6286} |
| `chromeRendererPssKb` | {'int': 6286} |
| `chromeRenderers` | {'int': 6286} |
| `chromeTabs` | {'int': 6286} |
| `chromeTabsProbedProfiles` | {'int': 6286} |
| `chromeUtilityPssKb` | {'int': 6286} |
| `desktopPssKb` | {'int': 6286} |
| `hostPssKb` | {'int': 6286} |
| `kind` | {'str': 6286} |
| `memAvailableKb` | {'int': 6286} |
| `memTotalKb` | {'int': 6286} |
| `otherPssKb` | {'int': 6286} |
| `processes` | {'int': 6286} |
| `pssFallbackProcesses` | {'int': 6286} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
