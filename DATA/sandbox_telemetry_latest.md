# sandbox_telemetry_parse — 2026-12-17 17:35:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4972432 lines=10795
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4848 |
| `process_role_sample` | 4848 |
| `store_fuse_start` | 1089 |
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
| `chromeBrowserPssKb` | {'int': 4848} |
| `chromeGpuPssKb` | {'int': 4848} |
| `chromeOtherPssKb` | {'int': 4848} |
| `chromeProcesses` | {'int': 4848} |
| `chromeProfiles` | {'int': 4848} |
| `chromeRendererMaxPssKb` | {'int': 4848} |
| `chromeRendererPssKb` | {'int': 4848} |
| `chromeRenderers` | {'int': 4848} |
| `chromeTabs` | {'int': 4848} |
| `chromeTabsProbedProfiles` | {'int': 4848} |
| `chromeUtilityPssKb` | {'int': 4848} |
| `desktopPssKb` | {'int': 4848} |
| `hostPssKb` | {'int': 4848} |
| `kind` | {'str': 4848} |
| `memAvailableKb` | {'int': 4848} |
| `memTotalKb` | {'int': 4848} |
| `otherPssKb` | {'int': 4848} |
| `processes` | {'int': 4848} |
| `pssFallbackProcesses` | {'int': 4848} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4848} |
| `boundedLogPssKb` | {'int': 4848} |
| `boxNodeOtherPssKb` | {'int': 4848} |
| `cookiePersistPssKb` | {'int': 4848} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4848} |
| `execDaemonWindowProcesses` | {'int': 4848} |
| `execDaemonWindowPssKb` | {'int': 4848} |
| `kind` | {'str': 4848} |
| `playwrightServerPssKb` | {'int': 4848} |
| `playwrightWorkerPssKb` | {'int': 4848} |
| `sandHostPssKb` | {'int': 4848} |
| `sessionSyncPssKb` | {'int': 4848} |
| `supervisorPssKb` | {'int': 4848} |
| `uaGovernorPssKb` | {'int': 4848} |
| `unrecognizedNodeProcesses` | {'int': 4848} |
| `unrecognizedNodePssKb` | {'int': 4848} |
| `webBotAuthPssKb` | {'int': 4848} |
| `windowRouterPssKb` | {'int': 4848} |
| `xfcePanelPssKb` | {'int': 4848} |
| `xvfbPssKb` | {'int': 4848} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1089} |
| `kind` | {'str': 1089} |
| `source` | {'str': 1089} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4848 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
