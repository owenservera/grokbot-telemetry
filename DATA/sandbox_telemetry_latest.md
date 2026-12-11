# sandbox_telemetry_parse — 2026-12-11 01:06:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3964025 lines=8776
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8758 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8758} |
| `chromeGpuPssKb` | {'int': 8758} |
| `chromeOtherPssKb` | {'int': 8758} |
| `chromeProcesses` | {'int': 8758} |
| `chromeProfiles` | {'int': 8758} |
| `chromeRendererMaxPssKb` | {'int': 8758} |
| `chromeRendererPssKb` | {'int': 8758} |
| `chromeRenderers` | {'int': 8758} |
| `chromeTabs` | {'int': 8758} |
| `chromeTabsProbedProfiles` | {'int': 8758} |
| `chromeUtilityPssKb` | {'int': 8758} |
| `desktopPssKb` | {'int': 8758} |
| `hostPssKb` | {'int': 8758} |
| `kind` | {'str': 8758} |
| `memAvailableKb` | {'int': 8758} |
| `memTotalKb` | {'int': 8758} |
| `otherPssKb` | {'int': 8758} |
| `processes` | {'int': 8758} |
| `pssFallbackProcesses` | {'int': 8758} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
