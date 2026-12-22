# sandbox_telemetry_parse — 2026-12-22 20:59:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7902261 lines=17143
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7709 |
| `process_role_sample` | 7709 |
| `store_fuse_start` | 1713 |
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
| `chromeBrowserPssKb` | {'int': 7709} |
| `chromeGpuPssKb` | {'int': 7709} |
| `chromeOtherPssKb` | {'int': 7709} |
| `chromeProcesses` | {'int': 7709} |
| `chromeProfiles` | {'int': 7709} |
| `chromeRendererMaxPssKb` | {'int': 7709} |
| `chromeRendererPssKb` | {'int': 7709} |
| `chromeRenderers` | {'int': 7709} |
| `chromeTabs` | {'int': 7709} |
| `chromeTabsProbedProfiles` | {'int': 7709} |
| `chromeUtilityPssKb` | {'int': 7709} |
| `desktopPssKb` | {'int': 7709} |
| `hostPssKb` | {'int': 7709} |
| `kind` | {'str': 7709} |
| `memAvailableKb` | {'int': 7709} |
| `memTotalKb` | {'int': 7709} |
| `otherPssKb` | {'int': 7709} |
| `processes` | {'int': 7709} |
| `pssFallbackProcesses` | {'int': 7709} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7709} |
| `boundedLogPssKb` | {'int': 7709} |
| `boxNodeOtherPssKb` | {'int': 7709} |
| `cookiePersistPssKb` | {'int': 7709} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7709} |
| `execDaemonWindowProcesses` | {'int': 7709} |
| `execDaemonWindowPssKb` | {'int': 7709} |
| `kind` | {'str': 7709} |
| `playwrightServerPssKb` | {'int': 7709} |
| `playwrightWorkerPssKb` | {'int': 7709} |
| `sandHostPssKb` | {'int': 7709} |
| `sessionSyncPssKb` | {'int': 7709} |
| `supervisorPssKb` | {'int': 7709} |
| `uaGovernorPssKb` | {'int': 7709} |
| `unrecognizedNodeProcesses` | {'int': 7709} |
| `unrecognizedNodePssKb` | {'int': 7709} |
| `webBotAuthPssKb` | {'int': 7709} |
| `windowRouterPssKb` | {'int': 7709} |
| `xfcePanelPssKb` | {'int': 7709} |
| `xvfbPssKb` | {'int': 7709} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1713} |
| `kind` | {'str': 1713} |
| `source` | {'str': 1713} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7709 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
