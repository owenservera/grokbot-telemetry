# sandbox_telemetry_parse — 2026-11-30 03:05:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1675273 lines=3709
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3701 |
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
| `chromeBrowserPssKb` | {'int': 3701} |
| `chromeGpuPssKb` | {'int': 3701} |
| `chromeOtherPssKb` | {'int': 3701} |
| `chromeProcesses` | {'int': 3701} |
| `chromeProfiles` | {'int': 3701} |
| `chromeRendererMaxPssKb` | {'int': 3701} |
| `chromeRendererPssKb` | {'int': 3701} |
| `chromeRenderers` | {'int': 3701} |
| `chromeTabs` | {'int': 3701} |
| `chromeTabsProbedProfiles` | {'int': 3701} |
| `chromeUtilityPssKb` | {'int': 3701} |
| `desktopPssKb` | {'int': 3701} |
| `hostPssKb` | {'int': 3701} |
| `kind` | {'str': 3701} |
| `memAvailableKb` | {'int': 3701} |
| `memTotalKb` | {'int': 3701} |
| `otherPssKb` | {'int': 3701} |
| `processes` | {'int': 3701} |
| `pssFallbackProcesses` | {'int': 3701} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
