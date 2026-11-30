# sandbox_telemetry_parse — 2026-12-01 00:54:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2098700 lines=4645
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4637 |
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
| `chromeBrowserPssKb` | {'int': 4637} |
| `chromeGpuPssKb` | {'int': 4637} |
| `chromeOtherPssKb` | {'int': 4637} |
| `chromeProcesses` | {'int': 4637} |
| `chromeProfiles` | {'int': 4637} |
| `chromeRendererMaxPssKb` | {'int': 4637} |
| `chromeRendererPssKb` | {'int': 4637} |
| `chromeRenderers` | {'int': 4637} |
| `chromeTabs` | {'int': 4637} |
| `chromeTabsProbedProfiles` | {'int': 4637} |
| `chromeUtilityPssKb` | {'int': 4637} |
| `desktopPssKb` | {'int': 4637} |
| `hostPssKb` | {'int': 4637} |
| `kind` | {'str': 4637} |
| `memAvailableKb` | {'int': 4637} |
| `memTotalKb` | {'int': 4637} |
| `otherPssKb` | {'int': 4637} |
| `processes` | {'int': 4637} |
| `pssFallbackProcesses` | {'int': 4637} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
