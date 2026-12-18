# sandbox_telemetry_parse — 2026-12-18 13:58:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5855809 lines=12703
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5711 |
| `process_role_sample` | 5711 |
| `store_fuse_start` | 1271 |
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
| `chromeBrowserPssKb` | {'int': 5711} |
| `chromeGpuPssKb` | {'int': 5711} |
| `chromeOtherPssKb` | {'int': 5711} |
| `chromeProcesses` | {'int': 5711} |
| `chromeProfiles` | {'int': 5711} |
| `chromeRendererMaxPssKb` | {'int': 5711} |
| `chromeRendererPssKb` | {'int': 5711} |
| `chromeRenderers` | {'int': 5711} |
| `chromeTabs` | {'int': 5711} |
| `chromeTabsProbedProfiles` | {'int': 5711} |
| `chromeUtilityPssKb` | {'int': 5711} |
| `desktopPssKb` | {'int': 5711} |
| `hostPssKb` | {'int': 5711} |
| `kind` | {'str': 5711} |
| `memAvailableKb` | {'int': 5711} |
| `memTotalKb` | {'int': 5711} |
| `otherPssKb` | {'int': 5711} |
| `processes` | {'int': 5711} |
| `pssFallbackProcesses` | {'int': 5711} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5711} |
| `boundedLogPssKb` | {'int': 5711} |
| `boxNodeOtherPssKb` | {'int': 5711} |
| `cookiePersistPssKb` | {'int': 5711} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5711} |
| `execDaemonWindowProcesses` | {'int': 5711} |
| `execDaemonWindowPssKb` | {'int': 5711} |
| `kind` | {'str': 5711} |
| `playwrightServerPssKb` | {'int': 5711} |
| `playwrightWorkerPssKb` | {'int': 5711} |
| `sandHostPssKb` | {'int': 5711} |
| `sessionSyncPssKb` | {'int': 5711} |
| `supervisorPssKb` | {'int': 5711} |
| `uaGovernorPssKb` | {'int': 5711} |
| `unrecognizedNodeProcesses` | {'int': 5711} |
| `unrecognizedNodePssKb` | {'int': 5711} |
| `webBotAuthPssKb` | {'int': 5711} |
| `windowRouterPssKb` | {'int': 5711} |
| `xfcePanelPssKb` | {'int': 5711} |
| `xvfbPssKb` | {'int': 5711} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1271} |
| `kind` | {'str': 1271} |
| `source` | {'str': 1271} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5711 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
