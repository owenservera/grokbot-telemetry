# sandbox_telemetry_parse — 2026-12-22 03:04:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7173354 lines=15554
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7000 |
| `process_role_sample` | 7000 |
| `store_fuse_start` | 1542 |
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
| `chromeBrowserPssKb` | {'int': 7000} |
| `chromeGpuPssKb` | {'int': 7000} |
| `chromeOtherPssKb` | {'int': 7000} |
| `chromeProcesses` | {'int': 7000} |
| `chromeProfiles` | {'int': 7000} |
| `chromeRendererMaxPssKb` | {'int': 7000} |
| `chromeRendererPssKb` | {'int': 7000} |
| `chromeRenderers` | {'int': 7000} |
| `chromeTabs` | {'int': 7000} |
| `chromeTabsProbedProfiles` | {'int': 7000} |
| `chromeUtilityPssKb` | {'int': 7000} |
| `desktopPssKb` | {'int': 7000} |
| `hostPssKb` | {'int': 7000} |
| `kind` | {'str': 7000} |
| `memAvailableKb` | {'int': 7000} |
| `memTotalKb` | {'int': 7000} |
| `otherPssKb` | {'int': 7000} |
| `processes` | {'int': 7000} |
| `pssFallbackProcesses` | {'int': 7000} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7000} |
| `boundedLogPssKb` | {'int': 7000} |
| `boxNodeOtherPssKb` | {'int': 7000} |
| `cookiePersistPssKb` | {'int': 7000} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7000} |
| `execDaemonWindowProcesses` | {'int': 7000} |
| `execDaemonWindowPssKb` | {'int': 7000} |
| `kind` | {'str': 7000} |
| `playwrightServerPssKb` | {'int': 7000} |
| `playwrightWorkerPssKb` | {'int': 7000} |
| `sandHostPssKb` | {'int': 7000} |
| `sessionSyncPssKb` | {'int': 7000} |
| `supervisorPssKb` | {'int': 7000} |
| `uaGovernorPssKb` | {'int': 7000} |
| `unrecognizedNodeProcesses` | {'int': 7000} |
| `unrecognizedNodePssKb` | {'int': 7000} |
| `webBotAuthPssKb` | {'int': 7000} |
| `windowRouterPssKb` | {'int': 7000} |
| `xfcePanelPssKb` | {'int': 7000} |
| `xvfbPssKb` | {'int': 7000} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1542} |
| `kind` | {'str': 1542} |
| `source` | {'str': 1542} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7000 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
