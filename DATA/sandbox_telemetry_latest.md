# sandbox_telemetry_parse — 2026-12-02 02:47:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2580014 lines=5711
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5701 |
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
| `chromeBrowserPssKb` | {'int': 5701} |
| `chromeGpuPssKb` | {'int': 5701} |
| `chromeOtherPssKb` | {'int': 5701} |
| `chromeProcesses` | {'int': 5701} |
| `chromeProfiles` | {'int': 5701} |
| `chromeRendererMaxPssKb` | {'int': 5701} |
| `chromeRendererPssKb` | {'int': 5701} |
| `chromeRenderers` | {'int': 5701} |
| `chromeTabs` | {'int': 5701} |
| `chromeTabsProbedProfiles` | {'int': 5701} |
| `chromeUtilityPssKb` | {'int': 5701} |
| `desktopPssKb` | {'int': 5701} |
| `hostPssKb` | {'int': 5701} |
| `kind` | {'str': 5701} |
| `memAvailableKb` | {'int': 5701} |
| `memTotalKb` | {'int': 5701} |
| `otherPssKb` | {'int': 5701} |
| `processes` | {'int': 5701} |
| `pssFallbackProcesses` | {'int': 5701} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
