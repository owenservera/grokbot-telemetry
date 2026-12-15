# sandbox_telemetry_parse — 2026-12-15 22:07:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3013380 lines=6596
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2939 |
| `process_role_sample` | 2939 |
| `store_fuse_start` | 708 |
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
| `chromeBrowserPssKb` | {'int': 2939} |
| `chromeGpuPssKb` | {'int': 2939} |
| `chromeOtherPssKb` | {'int': 2939} |
| `chromeProcesses` | {'int': 2939} |
| `chromeProfiles` | {'int': 2939} |
| `chromeRendererMaxPssKb` | {'int': 2939} |
| `chromeRendererPssKb` | {'int': 2939} |
| `chromeRenderers` | {'int': 2939} |
| `chromeTabs` | {'int': 2939} |
| `chromeTabsProbedProfiles` | {'int': 2939} |
| `chromeUtilityPssKb` | {'int': 2939} |
| `desktopPssKb` | {'int': 2939} |
| `hostPssKb` | {'int': 2939} |
| `kind` | {'str': 2939} |
| `memAvailableKb` | {'int': 2939} |
| `memTotalKb` | {'int': 2939} |
| `otherPssKb` | {'int': 2939} |
| `processes` | {'int': 2939} |
| `pssFallbackProcesses` | {'int': 2939} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2939} |
| `boundedLogPssKb` | {'int': 2939} |
| `boxNodeOtherPssKb` | {'int': 2939} |
| `cookiePersistPssKb` | {'int': 2939} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2939} |
| `execDaemonWindowProcesses` | {'int': 2939} |
| `execDaemonWindowPssKb` | {'int': 2939} |
| `kind` | {'str': 2939} |
| `playwrightServerPssKb` | {'int': 2939} |
| `playwrightWorkerPssKb` | {'int': 2939} |
| `sandHostPssKb` | {'int': 2939} |
| `sessionSyncPssKb` | {'int': 2939} |
| `supervisorPssKb` | {'int': 2939} |
| `uaGovernorPssKb` | {'int': 2939} |
| `unrecognizedNodeProcesses` | {'int': 2939} |
| `unrecognizedNodePssKb` | {'int': 2939} |
| `webBotAuthPssKb` | {'int': 2939} |
| `windowRouterPssKb` | {'int': 2939} |
| `xfcePanelPssKb` | {'int': 2939} |
| `xvfbPssKb` | {'int': 2939} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 708} |
| `kind` | {'str': 708} |
| `source` | {'str': 708} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2939 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
