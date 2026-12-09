# sandbox_telemetry_parse — 2026-12-09 09:46:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3166541 lines=7011
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6997 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6997} |
| `chromeGpuPssKb` | {'int': 6997} |
| `chromeOtherPssKb` | {'int': 6997} |
| `chromeProcesses` | {'int': 6997} |
| `chromeProfiles` | {'int': 6997} |
| `chromeRendererMaxPssKb` | {'int': 6997} |
| `chromeRendererPssKb` | {'int': 6997} |
| `chromeRenderers` | {'int': 6997} |
| `chromeTabs` | {'int': 6997} |
| `chromeTabsProbedProfiles` | {'int': 6997} |
| `chromeUtilityPssKb` | {'int': 6997} |
| `desktopPssKb` | {'int': 6997} |
| `hostPssKb` | {'int': 6997} |
| `kind` | {'str': 6997} |
| `memAvailableKb` | {'int': 6997} |
| `memTotalKb` | {'int': 6997} |
| `otherPssKb` | {'int': 6997} |
| `processes` | {'int': 6997} |
| `pssFallbackProcesses` | {'int': 6997} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
