# sandbox_telemetry_parse — 2026-12-02 10:08:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2724706 lines=6031
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6021 |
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
| `chromeBrowserPssKb` | {'int': 6021} |
| `chromeGpuPssKb` | {'int': 6021} |
| `chromeOtherPssKb` | {'int': 6021} |
| `chromeProcesses` | {'int': 6021} |
| `chromeProfiles` | {'int': 6021} |
| `chromeRendererMaxPssKb` | {'int': 6021} |
| `chromeRendererPssKb` | {'int': 6021} |
| `chromeRenderers` | {'int': 6021} |
| `chromeTabs` | {'int': 6021} |
| `chromeTabsProbedProfiles` | {'int': 6021} |
| `chromeUtilityPssKb` | {'int': 6021} |
| `desktopPssKb` | {'int': 6021} |
| `hostPssKb` | {'int': 6021} |
| `kind` | {'str': 6021} |
| `memAvailableKb` | {'int': 6021} |
| `memTotalKb` | {'int': 6021} |
| `otherPssKb` | {'int': 6021} |
| `processes` | {'int': 6021} |
| `pssFallbackProcesses` | {'int': 6021} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
