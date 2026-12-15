# sandbox_telemetry_parse — 2026-12-15 20:14:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2920663 lines=6405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2848 |
| `process_role_sample` | 2848 |
| `store_fuse_start` | 699 |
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
| `chromeBrowserPssKb` | {'int': 2848} |
| `chromeGpuPssKb` | {'int': 2848} |
| `chromeOtherPssKb` | {'int': 2848} |
| `chromeProcesses` | {'int': 2848} |
| `chromeProfiles` | {'int': 2848} |
| `chromeRendererMaxPssKb` | {'int': 2848} |
| `chromeRendererPssKb` | {'int': 2848} |
| `chromeRenderers` | {'int': 2848} |
| `chromeTabs` | {'int': 2848} |
| `chromeTabsProbedProfiles` | {'int': 2848} |
| `chromeUtilityPssKb` | {'int': 2848} |
| `desktopPssKb` | {'int': 2848} |
| `hostPssKb` | {'int': 2848} |
| `kind` | {'str': 2848} |
| `memAvailableKb` | {'int': 2848} |
| `memTotalKb` | {'int': 2848} |
| `otherPssKb` | {'int': 2848} |
| `processes` | {'int': 2848} |
| `pssFallbackProcesses` | {'int': 2848} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2848} |
| `boundedLogPssKb` | {'int': 2848} |
| `boxNodeOtherPssKb` | {'int': 2848} |
| `cookiePersistPssKb` | {'int': 2848} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2848} |
| `execDaemonWindowProcesses` | {'int': 2848} |
| `execDaemonWindowPssKb` | {'int': 2848} |
| `kind` | {'str': 2848} |
| `playwrightServerPssKb` | {'int': 2848} |
| `playwrightWorkerPssKb` | {'int': 2848} |
| `sandHostPssKb` | {'int': 2848} |
| `sessionSyncPssKb` | {'int': 2848} |
| `supervisorPssKb` | {'int': 2848} |
| `uaGovernorPssKb` | {'int': 2848} |
| `unrecognizedNodeProcesses` | {'int': 2848} |
| `unrecognizedNodePssKb` | {'int': 2848} |
| `webBotAuthPssKb` | {'int': 2848} |
| `windowRouterPssKb` | {'int': 2848} |
| `xfcePanelPssKb` | {'int': 2848} |
| `xvfbPssKb` | {'int': 2848} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 699} |
| `kind` | {'str': 699} |
| `source` | {'str': 699} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2848 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
