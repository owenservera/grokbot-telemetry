# sandbox_telemetry_parse — 2026-12-16 13:22:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3656102 lines=7988
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3564 |
| `process_role_sample` | 3564 |
| `store_fuse_start` | 850 |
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
| `chromeBrowserPssKb` | {'int': 3564} |
| `chromeGpuPssKb` | {'int': 3564} |
| `chromeOtherPssKb` | {'int': 3564} |
| `chromeProcesses` | {'int': 3564} |
| `chromeProfiles` | {'int': 3564} |
| `chromeRendererMaxPssKb` | {'int': 3564} |
| `chromeRendererPssKb` | {'int': 3564} |
| `chromeRenderers` | {'int': 3564} |
| `chromeTabs` | {'int': 3564} |
| `chromeTabsProbedProfiles` | {'int': 3564} |
| `chromeUtilityPssKb` | {'int': 3564} |
| `desktopPssKb` | {'int': 3564} |
| `hostPssKb` | {'int': 3564} |
| `kind` | {'str': 3564} |
| `memAvailableKb` | {'int': 3564} |
| `memTotalKb` | {'int': 3564} |
| `otherPssKb` | {'int': 3564} |
| `processes` | {'int': 3564} |
| `pssFallbackProcesses` | {'int': 3564} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3564} |
| `boundedLogPssKb` | {'int': 3564} |
| `boxNodeOtherPssKb` | {'int': 3564} |
| `cookiePersistPssKb` | {'int': 3564} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3564} |
| `execDaemonWindowProcesses` | {'int': 3564} |
| `execDaemonWindowPssKb` | {'int': 3564} |
| `kind` | {'str': 3564} |
| `playwrightServerPssKb` | {'int': 3564} |
| `playwrightWorkerPssKb` | {'int': 3564} |
| `sandHostPssKb` | {'int': 3564} |
| `sessionSyncPssKb` | {'int': 3564} |
| `supervisorPssKb` | {'int': 3564} |
| `uaGovernorPssKb` | {'int': 3564} |
| `unrecognizedNodeProcesses` | {'int': 3564} |
| `unrecognizedNodePssKb` | {'int': 3564} |
| `webBotAuthPssKb` | {'int': 3564} |
| `windowRouterPssKb` | {'int': 3564} |
| `xfcePanelPssKb` | {'int': 3564} |
| `xvfbPssKb` | {'int': 3564} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 850} |
| `kind` | {'str': 850} |
| `source` | {'str': 850} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3564 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
