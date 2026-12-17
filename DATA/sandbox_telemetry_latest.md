# sandbox_telemetry_parse — 2026-12-17 06:58:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4476127 lines=9735
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4364 |
| `process_role_sample` | 4364 |
| `store_fuse_start` | 997 |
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
| `chromeBrowserPssKb` | {'int': 4364} |
| `chromeGpuPssKb` | {'int': 4364} |
| `chromeOtherPssKb` | {'int': 4364} |
| `chromeProcesses` | {'int': 4364} |
| `chromeProfiles` | {'int': 4364} |
| `chromeRendererMaxPssKb` | {'int': 4364} |
| `chromeRendererPssKb` | {'int': 4364} |
| `chromeRenderers` | {'int': 4364} |
| `chromeTabs` | {'int': 4364} |
| `chromeTabsProbedProfiles` | {'int': 4364} |
| `chromeUtilityPssKb` | {'int': 4364} |
| `desktopPssKb` | {'int': 4364} |
| `hostPssKb` | {'int': 4364} |
| `kind` | {'str': 4364} |
| `memAvailableKb` | {'int': 4364} |
| `memTotalKb` | {'int': 4364} |
| `otherPssKb` | {'int': 4364} |
| `processes` | {'int': 4364} |
| `pssFallbackProcesses` | {'int': 4364} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4364} |
| `boundedLogPssKb` | {'int': 4364} |
| `boxNodeOtherPssKb` | {'int': 4364} |
| `cookiePersistPssKb` | {'int': 4364} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4364} |
| `execDaemonWindowProcesses` | {'int': 4364} |
| `execDaemonWindowPssKb` | {'int': 4364} |
| `kind` | {'str': 4364} |
| `playwrightServerPssKb` | {'int': 4364} |
| `playwrightWorkerPssKb` | {'int': 4364} |
| `sandHostPssKb` | {'int': 4364} |
| `sessionSyncPssKb` | {'int': 4364} |
| `supervisorPssKb` | {'int': 4364} |
| `uaGovernorPssKb` | {'int': 4364} |
| `unrecognizedNodeProcesses` | {'int': 4364} |
| `unrecognizedNodePssKb` | {'int': 4364} |
| `webBotAuthPssKb` | {'int': 4364} |
| `windowRouterPssKb` | {'int': 4364} |
| `xfcePanelPssKb` | {'int': 4364} |
| `xvfbPssKb` | {'int': 4364} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 997} |
| `kind` | {'str': 997} |
| `source` | {'str': 997} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4364 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
