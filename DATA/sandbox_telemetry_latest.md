# sandbox_telemetry_parse — 2026-12-01 02:32:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2127640 lines=4709
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4701 |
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
| `chromeBrowserPssKb` | {'int': 4701} |
| `chromeGpuPssKb` | {'int': 4701} |
| `chromeOtherPssKb` | {'int': 4701} |
| `chromeProcesses` | {'int': 4701} |
| `chromeProfiles` | {'int': 4701} |
| `chromeRendererMaxPssKb` | {'int': 4701} |
| `chromeRendererPssKb` | {'int': 4701} |
| `chromeRenderers` | {'int': 4701} |
| `chromeTabs` | {'int': 4701} |
| `chromeTabsProbedProfiles` | {'int': 4701} |
| `chromeUtilityPssKb` | {'int': 4701} |
| `desktopPssKb` | {'int': 4701} |
| `hostPssKb` | {'int': 4701} |
| `kind` | {'str': 4701} |
| `memAvailableKb` | {'int': 4701} |
| `memTotalKb` | {'int': 4701} |
| `otherPssKb` | {'int': 4701} |
| `processes` | {'int': 4701} |
| `pssFallbackProcesses` | {'int': 4701} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
