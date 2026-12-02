# sandbox_telemetry_parse — 2026-12-02 02:56:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2583630 lines=5719
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5709 |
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
| `chromeBrowserPssKb` | {'int': 5709} |
| `chromeGpuPssKb` | {'int': 5709} |
| `chromeOtherPssKb` | {'int': 5709} |
| `chromeProcesses` | {'int': 5709} |
| `chromeProfiles` | {'int': 5709} |
| `chromeRendererMaxPssKb` | {'int': 5709} |
| `chromeRendererPssKb` | {'int': 5709} |
| `chromeRenderers` | {'int': 5709} |
| `chromeTabs` | {'int': 5709} |
| `chromeTabsProbedProfiles` | {'int': 5709} |
| `chromeUtilityPssKb` | {'int': 5709} |
| `desktopPssKb` | {'int': 5709} |
| `hostPssKb` | {'int': 5709} |
| `kind` | {'str': 5709} |
| `memAvailableKb` | {'int': 5709} |
| `memTotalKb` | {'int': 5709} |
| `otherPssKb` | {'int': 5709} |
| `processes` | {'int': 5709} |
| `pssFallbackProcesses` | {'int': 5709} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
