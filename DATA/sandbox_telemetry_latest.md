# sandbox_telemetry_parse — 2026-12-02 15:15:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2827394 lines=6258
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6248 |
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
| `chromeBrowserPssKb` | {'int': 6248} |
| `chromeGpuPssKb` | {'int': 6248} |
| `chromeOtherPssKb` | {'int': 6248} |
| `chromeProcesses` | {'int': 6248} |
| `chromeProfiles` | {'int': 6248} |
| `chromeRendererMaxPssKb` | {'int': 6248} |
| `chromeRendererPssKb` | {'int': 6248} |
| `chromeRenderers` | {'int': 6248} |
| `chromeTabs` | {'int': 6248} |
| `chromeTabsProbedProfiles` | {'int': 6248} |
| `chromeUtilityPssKb` | {'int': 6248} |
| `desktopPssKb` | {'int': 6248} |
| `hostPssKb` | {'int': 6248} |
| `kind` | {'str': 6248} |
| `memAvailableKb` | {'int': 6248} |
| `memTotalKb` | {'int': 6248} |
| `otherPssKb` | {'int': 6248} |
| `processes` | {'int': 6248} |
| `pssFallbackProcesses` | {'int': 6248} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
