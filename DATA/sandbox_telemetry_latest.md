# sandbox_telemetry_parse — 2026-12-08 00:22:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2490939 lines=5516
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5504 |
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
| `chromeBrowserPssKb` | {'int': 5504} |
| `chromeGpuPssKb` | {'int': 5504} |
| `chromeOtherPssKb` | {'int': 5504} |
| `chromeProcesses` | {'int': 5504} |
| `chromeProfiles` | {'int': 5504} |
| `chromeRendererMaxPssKb` | {'int': 5504} |
| `chromeRendererPssKb` | {'int': 5504} |
| `chromeRenderers` | {'int': 5504} |
| `chromeTabs` | {'int': 5504} |
| `chromeTabsProbedProfiles` | {'int': 5504} |
| `chromeUtilityPssKb` | {'int': 5504} |
| `desktopPssKb` | {'int': 5504} |
| `hostPssKb` | {'int': 5504} |
| `kind` | {'str': 5504} |
| `memAvailableKb` | {'int': 5504} |
| `memTotalKb` | {'int': 5504} |
| `otherPssKb` | {'int': 5504} |
| `processes` | {'int': 5504} |
| `pssFallbackProcesses` | {'int': 5504} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
