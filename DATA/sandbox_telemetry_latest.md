# sandbox_telemetry_parse — 2026-12-02 02:30:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2573229 lines=5696
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5686 |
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
| `chromeBrowserPssKb` | {'int': 5686} |
| `chromeGpuPssKb` | {'int': 5686} |
| `chromeOtherPssKb` | {'int': 5686} |
| `chromeProcesses` | {'int': 5686} |
| `chromeProfiles` | {'int': 5686} |
| `chromeRendererMaxPssKb` | {'int': 5686} |
| `chromeRendererPssKb` | {'int': 5686} |
| `chromeRenderers` | {'int': 5686} |
| `chromeTabs` | {'int': 5686} |
| `chromeTabsProbedProfiles` | {'int': 5686} |
| `chromeUtilityPssKb` | {'int': 5686} |
| `desktopPssKb` | {'int': 5686} |
| `hostPssKb` | {'int': 5686} |
| `kind` | {'str': 5686} |
| `memAvailableKb` | {'int': 5686} |
| `memTotalKb` | {'int': 5686} |
| `otherPssKb` | {'int': 5686} |
| `processes` | {'int': 5686} |
| `pssFallbackProcesses` | {'int': 5686} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
