# sandbox_telemetry_parse — 2026-12-01 14:52:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2360069 lines=5223
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5215 |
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
| `chromeBrowserPssKb` | {'int': 5215} |
| `chromeGpuPssKb` | {'int': 5215} |
| `chromeOtherPssKb` | {'int': 5215} |
| `chromeProcesses` | {'int': 5215} |
| `chromeProfiles` | {'int': 5215} |
| `chromeRendererMaxPssKb` | {'int': 5215} |
| `chromeRendererPssKb` | {'int': 5215} |
| `chromeRenderers` | {'int': 5215} |
| `chromeTabs` | {'int': 5215} |
| `chromeTabsProbedProfiles` | {'int': 5215} |
| `chromeUtilityPssKb` | {'int': 5215} |
| `desktopPssKb` | {'int': 5215} |
| `hostPssKb` | {'int': 5215} |
| `kind` | {'str': 5215} |
| `memAvailableKb` | {'int': 5215} |
| `memTotalKb` | {'int': 5215} |
| `otherPssKb` | {'int': 5215} |
| `processes` | {'int': 5215} |
| `pssFallbackProcesses` | {'int': 5215} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
