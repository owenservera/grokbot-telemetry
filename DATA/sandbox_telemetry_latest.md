# sandbox_telemetry_parse — 2026-12-15 23:32:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3073226 lines=6728
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2997 |
| `process_role_sample` | 2997 |
| `store_fuse_start` | 724 |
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
| `chromeBrowserPssKb` | {'int': 2997} |
| `chromeGpuPssKb` | {'int': 2997} |
| `chromeOtherPssKb` | {'int': 2997} |
| `chromeProcesses` | {'int': 2997} |
| `chromeProfiles` | {'int': 2997} |
| `chromeRendererMaxPssKb` | {'int': 2997} |
| `chromeRendererPssKb` | {'int': 2997} |
| `chromeRenderers` | {'int': 2997} |
| `chromeTabs` | {'int': 2997} |
| `chromeTabsProbedProfiles` | {'int': 2997} |
| `chromeUtilityPssKb` | {'int': 2997} |
| `desktopPssKb` | {'int': 2997} |
| `hostPssKb` | {'int': 2997} |
| `kind` | {'str': 2997} |
| `memAvailableKb` | {'int': 2997} |
| `memTotalKb` | {'int': 2997} |
| `otherPssKb` | {'int': 2997} |
| `processes` | {'int': 2997} |
| `pssFallbackProcesses` | {'int': 2997} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2997} |
| `boundedLogPssKb` | {'int': 2997} |
| `boxNodeOtherPssKb` | {'int': 2997} |
| `cookiePersistPssKb` | {'int': 2997} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2997} |
| `execDaemonWindowProcesses` | {'int': 2997} |
| `execDaemonWindowPssKb` | {'int': 2997} |
| `kind` | {'str': 2997} |
| `playwrightServerPssKb` | {'int': 2997} |
| `playwrightWorkerPssKb` | {'int': 2997} |
| `sandHostPssKb` | {'int': 2997} |
| `sessionSyncPssKb` | {'int': 2997} |
| `supervisorPssKb` | {'int': 2997} |
| `uaGovernorPssKb` | {'int': 2997} |
| `unrecognizedNodeProcesses` | {'int': 2997} |
| `unrecognizedNodePssKb` | {'int': 2997} |
| `webBotAuthPssKb` | {'int': 2997} |
| `windowRouterPssKb` | {'int': 2997} |
| `xfcePanelPssKb` | {'int': 2997} |
| `xvfbPssKb` | {'int': 2997} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 724} |
| `kind` | {'str': 724} |
| `source` | {'str': 724} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2997 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
