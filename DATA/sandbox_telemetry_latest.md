# sandbox_telemetry_parse — 2026-12-01 15:19:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2370020 lines=5245
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5237 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 5237} |
| `chromeGpuPssKb` | {'int': 5237} |
| `chromeOtherPssKb` | {'int': 5237} |
| `chromeProcesses` | {'int': 5237} |
| `chromeProfiles` | {'int': 5237} |
| `chromeRendererMaxPssKb` | {'int': 5237} |
| `chromeRendererPssKb` | {'int': 5237} |
| `chromeRenderers` | {'int': 5237} |
| `chromeTabs` | {'int': 5237} |
| `chromeTabsProbedProfiles` | {'int': 5237} |
| `chromeUtilityPssKb` | {'int': 5237} |
| `desktopPssKb` | {'int': 5237} |
| `hostPssKb` | {'int': 5237} |
| `kind` | {'str': 5237} |
| `memAvailableKb` | {'int': 5237} |
| `memTotalKb` | {'int': 5237} |
| `otherPssKb` | {'int': 5237} |
| `processes` | {'int': 5237} |
| `pssFallbackProcesses` | {'int': 5237} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
