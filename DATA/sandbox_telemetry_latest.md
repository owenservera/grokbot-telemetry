# sandbox_telemetry_parse — 2026-12-22 15:08:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7659401 lines=16615
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7473 |
| `process_role_sample` | 7473 |
| `store_fuse_start` | 1657 |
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
| `chromeBrowserPssKb` | {'int': 7473} |
| `chromeGpuPssKb` | {'int': 7473} |
| `chromeOtherPssKb` | {'int': 7473} |
| `chromeProcesses` | {'int': 7473} |
| `chromeProfiles` | {'int': 7473} |
| `chromeRendererMaxPssKb` | {'int': 7473} |
| `chromeRendererPssKb` | {'int': 7473} |
| `chromeRenderers` | {'int': 7473} |
| `chromeTabs` | {'int': 7473} |
| `chromeTabsProbedProfiles` | {'int': 7473} |
| `chromeUtilityPssKb` | {'int': 7473} |
| `desktopPssKb` | {'int': 7473} |
| `hostPssKb` | {'int': 7473} |
| `kind` | {'str': 7473} |
| `memAvailableKb` | {'int': 7473} |
| `memTotalKb` | {'int': 7473} |
| `otherPssKb` | {'int': 7473} |
| `processes` | {'int': 7473} |
| `pssFallbackProcesses` | {'int': 7473} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7473} |
| `boundedLogPssKb` | {'int': 7473} |
| `boxNodeOtherPssKb` | {'int': 7473} |
| `cookiePersistPssKb` | {'int': 7473} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7473} |
| `execDaemonWindowProcesses` | {'int': 7473} |
| `execDaemonWindowPssKb` | {'int': 7473} |
| `kind` | {'str': 7473} |
| `playwrightServerPssKb` | {'int': 7473} |
| `playwrightWorkerPssKb` | {'int': 7473} |
| `sandHostPssKb` | {'int': 7473} |
| `sessionSyncPssKb` | {'int': 7473} |
| `supervisorPssKb` | {'int': 7473} |
| `uaGovernorPssKb` | {'int': 7473} |
| `unrecognizedNodeProcesses` | {'int': 7473} |
| `unrecognizedNodePssKb` | {'int': 7473} |
| `webBotAuthPssKb` | {'int': 7473} |
| `windowRouterPssKb` | {'int': 7473} |
| `xfcePanelPssKb` | {'int': 7473} |
| `xvfbPssKb` | {'int': 7473} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1657} |
| `kind` | {'str': 1657} |
| `source` | {'str': 1657} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7473 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
