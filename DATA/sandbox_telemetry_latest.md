# sandbox_telemetry_parse — 2026-12-15 18:19:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2835381 lines=6221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2765 |
| `process_role_sample` | 2765 |
| `store_fuse_start` | 681 |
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
| `chromeBrowserPssKb` | {'int': 2765} |
| `chromeGpuPssKb` | {'int': 2765} |
| `chromeOtherPssKb` | {'int': 2765} |
| `chromeProcesses` | {'int': 2765} |
| `chromeProfiles` | {'int': 2765} |
| `chromeRendererMaxPssKb` | {'int': 2765} |
| `chromeRendererPssKb` | {'int': 2765} |
| `chromeRenderers` | {'int': 2765} |
| `chromeTabs` | {'int': 2765} |
| `chromeTabsProbedProfiles` | {'int': 2765} |
| `chromeUtilityPssKb` | {'int': 2765} |
| `desktopPssKb` | {'int': 2765} |
| `hostPssKb` | {'int': 2765} |
| `kind` | {'str': 2765} |
| `memAvailableKb` | {'int': 2765} |
| `memTotalKb` | {'int': 2765} |
| `otherPssKb` | {'int': 2765} |
| `processes` | {'int': 2765} |
| `pssFallbackProcesses` | {'int': 2765} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2765} |
| `boundedLogPssKb` | {'int': 2765} |
| `boxNodeOtherPssKb` | {'int': 2765} |
| `cookiePersistPssKb` | {'int': 2765} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2765} |
| `execDaemonWindowProcesses` | {'int': 2765} |
| `execDaemonWindowPssKb` | {'int': 2765} |
| `kind` | {'str': 2765} |
| `playwrightServerPssKb` | {'int': 2765} |
| `playwrightWorkerPssKb` | {'int': 2765} |
| `sandHostPssKb` | {'int': 2765} |
| `sessionSyncPssKb` | {'int': 2765} |
| `supervisorPssKb` | {'int': 2765} |
| `uaGovernorPssKb` | {'int': 2765} |
| `unrecognizedNodeProcesses` | {'int': 2765} |
| `unrecognizedNodePssKb` | {'int': 2765} |
| `webBotAuthPssKb` | {'int': 2765} |
| `windowRouterPssKb` | {'int': 2765} |
| `xfcePanelPssKb` | {'int': 2765} |
| `xvfbPssKb` | {'int': 2765} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 681} |
| `kind` | {'str': 681} |
| `source` | {'str': 681} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2765 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
