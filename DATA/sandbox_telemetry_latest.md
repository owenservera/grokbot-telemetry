# sandbox_telemetry_parse — 2026-12-06 16:24:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1841191 lines=4081
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4069 |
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
| `chromeBrowserPssKb` | {'int': 4069} |
| `chromeGpuPssKb` | {'int': 4069} |
| `chromeOtherPssKb` | {'int': 4069} |
| `chromeProcesses` | {'int': 4069} |
| `chromeProfiles` | {'int': 4069} |
| `chromeRendererMaxPssKb` | {'int': 4069} |
| `chromeRendererPssKb` | {'int': 4069} |
| `chromeRenderers` | {'int': 4069} |
| `chromeTabs` | {'int': 4069} |
| `chromeTabsProbedProfiles` | {'int': 4069} |
| `chromeUtilityPssKb` | {'int': 4069} |
| `desktopPssKb` | {'int': 4069} |
| `hostPssKb` | {'int': 4069} |
| `kind` | {'str': 4069} |
| `memAvailableKb` | {'int': 4069} |
| `memTotalKb` | {'int': 4069} |
| `otherPssKb` | {'int': 4069} |
| `processes` | {'int': 4069} |
| `pssFallbackProcesses` | {'int': 4069} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
