# sandbox_telemetry_parse — 2026-12-22 17:38:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7767298 lines=16848
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7578 |
| `process_role_sample` | 7578 |
| `store_fuse_start` | 1680 |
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
| `chromeBrowserPssKb` | {'int': 7578} |
| `chromeGpuPssKb` | {'int': 7578} |
| `chromeOtherPssKb` | {'int': 7578} |
| `chromeProcesses` | {'int': 7578} |
| `chromeProfiles` | {'int': 7578} |
| `chromeRendererMaxPssKb` | {'int': 7578} |
| `chromeRendererPssKb` | {'int': 7578} |
| `chromeRenderers` | {'int': 7578} |
| `chromeTabs` | {'int': 7578} |
| `chromeTabsProbedProfiles` | {'int': 7578} |
| `chromeUtilityPssKb` | {'int': 7578} |
| `desktopPssKb` | {'int': 7578} |
| `hostPssKb` | {'int': 7578} |
| `kind` | {'str': 7578} |
| `memAvailableKb` | {'int': 7578} |
| `memTotalKb` | {'int': 7578} |
| `otherPssKb` | {'int': 7578} |
| `processes` | {'int': 7578} |
| `pssFallbackProcesses` | {'int': 7578} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7578} |
| `boundedLogPssKb` | {'int': 7578} |
| `boxNodeOtherPssKb` | {'int': 7578} |
| `cookiePersistPssKb` | {'int': 7578} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7578} |
| `execDaemonWindowProcesses` | {'int': 7578} |
| `execDaemonWindowPssKb` | {'int': 7578} |
| `kind` | {'str': 7578} |
| `playwrightServerPssKb` | {'int': 7578} |
| `playwrightWorkerPssKb` | {'int': 7578} |
| `sandHostPssKb` | {'int': 7578} |
| `sessionSyncPssKb` | {'int': 7578} |
| `supervisorPssKb` | {'int': 7578} |
| `uaGovernorPssKb` | {'int': 7578} |
| `unrecognizedNodeProcesses` | {'int': 7578} |
| `unrecognizedNodePssKb` | {'int': 7578} |
| `webBotAuthPssKb` | {'int': 7578} |
| `windowRouterPssKb` | {'int': 7578} |
| `xfcePanelPssKb` | {'int': 7578} |
| `xvfbPssKb` | {'int': 7578} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1680} |
| `kind` | {'str': 1680} |
| `source` | {'str': 1680} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7578 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
