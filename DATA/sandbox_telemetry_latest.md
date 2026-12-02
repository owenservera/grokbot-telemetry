# sandbox_telemetry_parse — 2026-12-02 19:58:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=94888 lines=218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 208 |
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
| `chromeBrowserPssKb` | {'int': 208} |
| `chromeGpuPssKb` | {'int': 208} |
| `chromeOtherPssKb` | {'int': 208} |
| `chromeProcesses` | {'int': 208} |
| `chromeProfiles` | {'int': 208} |
| `chromeRendererMaxPssKb` | {'int': 208} |
| `chromeRendererPssKb` | {'int': 208} |
| `chromeRenderers` | {'int': 208} |
| `chromeTabs` | {'int': 208} |
| `chromeTabsProbedProfiles` | {'int': 208} |
| `chromeUtilityPssKb` | {'int': 208} |
| `desktopPssKb` | {'int': 208} |
| `hostPssKb` | {'int': 208} |
| `kind` | {'str': 208} |
| `memAvailableKb` | {'int': 208} |
| `memTotalKb` | {'int': 208} |
| `otherPssKb` | {'int': 208} |
| `processes` | {'int': 208} |
| `pssFallbackProcesses` | {'int': 208} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
