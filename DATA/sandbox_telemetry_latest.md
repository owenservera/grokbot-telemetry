# sandbox_telemetry_parse — 2026-12-16 18:55:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3919868 lines=8542
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3822 |
| `process_role_sample` | 3822 |
| `store_fuse_start` | 888 |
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
| `chromeBrowserPssKb` | {'int': 3822} |
| `chromeGpuPssKb` | {'int': 3822} |
| `chromeOtherPssKb` | {'int': 3822} |
| `chromeProcesses` | {'int': 3822} |
| `chromeProfiles` | {'int': 3822} |
| `chromeRendererMaxPssKb` | {'int': 3822} |
| `chromeRendererPssKb` | {'int': 3822} |
| `chromeRenderers` | {'int': 3822} |
| `chromeTabs` | {'int': 3822} |
| `chromeTabsProbedProfiles` | {'int': 3822} |
| `chromeUtilityPssKb` | {'int': 3822} |
| `desktopPssKb` | {'int': 3822} |
| `hostPssKb` | {'int': 3822} |
| `kind` | {'str': 3822} |
| `memAvailableKb` | {'int': 3822} |
| `memTotalKb` | {'int': 3822} |
| `otherPssKb` | {'int': 3822} |
| `processes` | {'int': 3822} |
| `pssFallbackProcesses` | {'int': 3822} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3822} |
| `boundedLogPssKb` | {'int': 3822} |
| `boxNodeOtherPssKb` | {'int': 3822} |
| `cookiePersistPssKb` | {'int': 3822} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3822} |
| `execDaemonWindowProcesses` | {'int': 3822} |
| `execDaemonWindowPssKb` | {'int': 3822} |
| `kind` | {'str': 3822} |
| `playwrightServerPssKb` | {'int': 3822} |
| `playwrightWorkerPssKb` | {'int': 3822} |
| `sandHostPssKb` | {'int': 3822} |
| `sessionSyncPssKb` | {'int': 3822} |
| `supervisorPssKb` | {'int': 3822} |
| `uaGovernorPssKb` | {'int': 3822} |
| `unrecognizedNodeProcesses` | {'int': 3822} |
| `unrecognizedNodePssKb` | {'int': 3822} |
| `webBotAuthPssKb` | {'int': 3822} |
| `windowRouterPssKb` | {'int': 3822} |
| `xfcePanelPssKb` | {'int': 3822} |
| `xvfbPssKb` | {'int': 3822} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 888} |
| `kind` | {'str': 888} |
| `source` | {'str': 888} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3822 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
