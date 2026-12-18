# sandbox_telemetry_parse — 2026-12-18 16:16:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5945885 lines=12900
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5799 |
| `process_role_sample` | 5799 |
| `store_fuse_start` | 1292 |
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
| `chromeBrowserPssKb` | {'int': 5799} |
| `chromeGpuPssKb` | {'int': 5799} |
| `chromeOtherPssKb` | {'int': 5799} |
| `chromeProcesses` | {'int': 5799} |
| `chromeProfiles` | {'int': 5799} |
| `chromeRendererMaxPssKb` | {'int': 5799} |
| `chromeRendererPssKb` | {'int': 5799} |
| `chromeRenderers` | {'int': 5799} |
| `chromeTabs` | {'int': 5799} |
| `chromeTabsProbedProfiles` | {'int': 5799} |
| `chromeUtilityPssKb` | {'int': 5799} |
| `desktopPssKb` | {'int': 5799} |
| `hostPssKb` | {'int': 5799} |
| `kind` | {'str': 5799} |
| `memAvailableKb` | {'int': 5799} |
| `memTotalKb` | {'int': 5799} |
| `otherPssKb` | {'int': 5799} |
| `processes` | {'int': 5799} |
| `pssFallbackProcesses` | {'int': 5799} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5799} |
| `boundedLogPssKb` | {'int': 5799} |
| `boxNodeOtherPssKb` | {'int': 5799} |
| `cookiePersistPssKb` | {'int': 5799} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5799} |
| `execDaemonWindowProcesses` | {'int': 5799} |
| `execDaemonWindowPssKb` | {'int': 5799} |
| `kind` | {'str': 5799} |
| `playwrightServerPssKb` | {'int': 5799} |
| `playwrightWorkerPssKb` | {'int': 5799} |
| `sandHostPssKb` | {'int': 5799} |
| `sessionSyncPssKb` | {'int': 5799} |
| `supervisorPssKb` | {'int': 5799} |
| `uaGovernorPssKb` | {'int': 5799} |
| `unrecognizedNodeProcesses` | {'int': 5799} |
| `unrecognizedNodePssKb` | {'int': 5799} |
| `webBotAuthPssKb` | {'int': 5799} |
| `windowRouterPssKb` | {'int': 5799} |
| `xfcePanelPssKb` | {'int': 5799} |
| `xvfbPssKb` | {'int': 5799} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1292} |
| `kind` | {'str': 1292} |
| `source` | {'str': 1292} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5799 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
