# sandbox_telemetry_parse — 2026-12-06 19:24:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1904585 lines=4221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4209 |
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
| `chromeBrowserPssKb` | {'int': 4209} |
| `chromeGpuPssKb` | {'int': 4209} |
| `chromeOtherPssKb` | {'int': 4209} |
| `chromeProcesses` | {'int': 4209} |
| `chromeProfiles` | {'int': 4209} |
| `chromeRendererMaxPssKb` | {'int': 4209} |
| `chromeRendererPssKb` | {'int': 4209} |
| `chromeRenderers` | {'int': 4209} |
| `chromeTabs` | {'int': 4209} |
| `chromeTabsProbedProfiles` | {'int': 4209} |
| `chromeUtilityPssKb` | {'int': 4209} |
| `desktopPssKb` | {'int': 4209} |
| `hostPssKb` | {'int': 4209} |
| `kind` | {'str': 4209} |
| `memAvailableKb` | {'int': 4209} |
| `memTotalKb` | {'int': 4209} |
| `otherPssKb` | {'int': 4209} |
| `processes` | {'int': 4209} |
| `pssFallbackProcesses` | {'int': 4209} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
