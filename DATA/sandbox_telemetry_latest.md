# sandbox_telemetry_parse — 2026-12-03 00:02:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=178115 lines=402
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 392 |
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
| `chromeBrowserPssKb` | {'int': 392} |
| `chromeGpuPssKb` | {'int': 392} |
| `chromeOtherPssKb` | {'int': 392} |
| `chromeProcesses` | {'int': 392} |
| `chromeProfiles` | {'int': 392} |
| `chromeRendererMaxPssKb` | {'int': 392} |
| `chromeRendererPssKb` | {'int': 392} |
| `chromeRenderers` | {'int': 392} |
| `chromeTabs` | {'int': 392} |
| `chromeTabsProbedProfiles` | {'int': 392} |
| `chromeUtilityPssKb` | {'int': 392} |
| `desktopPssKb` | {'int': 392} |
| `hostPssKb` | {'int': 392} |
| `kind` | {'str': 392} |
| `memAvailableKb` | {'int': 392} |
| `memTotalKb` | {'int': 392} |
| `otherPssKb` | {'int': 392} |
| `processes` | {'int': 392} |
| `pssFallbackProcesses` | {'int': 392} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
