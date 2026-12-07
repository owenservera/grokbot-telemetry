# sandbox_telemetry_parse — 2026-12-07 01:32:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2027661 lines=4493
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4481 |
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
| `chromeBrowserPssKb` | {'int': 4481} |
| `chromeGpuPssKb` | {'int': 4481} |
| `chromeOtherPssKb` | {'int': 4481} |
| `chromeProcesses` | {'int': 4481} |
| `chromeProfiles` | {'int': 4481} |
| `chromeRendererMaxPssKb` | {'int': 4481} |
| `chromeRendererPssKb` | {'int': 4481} |
| `chromeRenderers` | {'int': 4481} |
| `chromeTabs` | {'int': 4481} |
| `chromeTabsProbedProfiles` | {'int': 4481} |
| `chromeUtilityPssKb` | {'int': 4481} |
| `desktopPssKb` | {'int': 4481} |
| `hostPssKb` | {'int': 4481} |
| `kind` | {'str': 4481} |
| `memAvailableKb` | {'int': 4481} |
| `memTotalKb` | {'int': 4481} |
| `otherPssKb` | {'int': 4481} |
| `processes` | {'int': 4481} |
| `pssFallbackProcesses` | {'int': 4481} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
