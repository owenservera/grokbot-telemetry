# sandbox_telemetry_parse — 2026-12-23 06:22:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8293609 lines=17986
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8090 |
| `process_role_sample` | 8090 |
| `store_fuse_start` | 1794 |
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
| `chromeBrowserPssKb` | {'int': 8090} |
| `chromeGpuPssKb` | {'int': 8090} |
| `chromeOtherPssKb` | {'int': 8090} |
| `chromeProcesses` | {'int': 8090} |
| `chromeProfiles` | {'int': 8090} |
| `chromeRendererMaxPssKb` | {'int': 8090} |
| `chromeRendererPssKb` | {'int': 8090} |
| `chromeRenderers` | {'int': 8090} |
| `chromeTabs` | {'int': 8090} |
| `chromeTabsProbedProfiles` | {'int': 8090} |
| `chromeUtilityPssKb` | {'int': 8090} |
| `desktopPssKb` | {'int': 8090} |
| `hostPssKb` | {'int': 8090} |
| `kind` | {'str': 8090} |
| `memAvailableKb` | {'int': 8090} |
| `memTotalKb` | {'int': 8090} |
| `otherPssKb` | {'int': 8090} |
| `processes` | {'int': 8090} |
| `pssFallbackProcesses` | {'int': 8090} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8090} |
| `boundedLogPssKb` | {'int': 8090} |
| `boxNodeOtherPssKb` | {'int': 8090} |
| `cookiePersistPssKb` | {'int': 8090} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8090} |
| `execDaemonWindowProcesses` | {'int': 8090} |
| `execDaemonWindowPssKb` | {'int': 8090} |
| `kind` | {'str': 8090} |
| `playwrightServerPssKb` | {'int': 8090} |
| `playwrightWorkerPssKb` | {'int': 8090} |
| `sandHostPssKb` | {'int': 8090} |
| `sessionSyncPssKb` | {'int': 8090} |
| `supervisorPssKb` | {'int': 8090} |
| `uaGovernorPssKb` | {'int': 8090} |
| `unrecognizedNodeProcesses` | {'int': 8090} |
| `unrecognizedNodePssKb` | {'int': 8090} |
| `webBotAuthPssKb` | {'int': 8090} |
| `windowRouterPssKb` | {'int': 8090} |
| `xfcePanelPssKb` | {'int': 8090} |
| `xvfbPssKb` | {'int': 8090} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1794} |
| `kind` | {'str': 1794} |
| `source` | {'str': 1794} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8090 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
