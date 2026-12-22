# sandbox_telemetry_parse — 2026-12-22 10:41:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7484437 lines=16234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7303 |
| `process_role_sample` | 7303 |
| `store_fuse_start` | 1616 |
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
| `chromeBrowserPssKb` | {'int': 7303} |
| `chromeGpuPssKb` | {'int': 7303} |
| `chromeOtherPssKb` | {'int': 7303} |
| `chromeProcesses` | {'int': 7303} |
| `chromeProfiles` | {'int': 7303} |
| `chromeRendererMaxPssKb` | {'int': 7303} |
| `chromeRendererPssKb` | {'int': 7303} |
| `chromeRenderers` | {'int': 7303} |
| `chromeTabs` | {'int': 7303} |
| `chromeTabsProbedProfiles` | {'int': 7303} |
| `chromeUtilityPssKb` | {'int': 7303} |
| `desktopPssKb` | {'int': 7303} |
| `hostPssKb` | {'int': 7303} |
| `kind` | {'str': 7303} |
| `memAvailableKb` | {'int': 7303} |
| `memTotalKb` | {'int': 7303} |
| `otherPssKb` | {'int': 7303} |
| `processes` | {'int': 7303} |
| `pssFallbackProcesses` | {'int': 7303} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7303} |
| `boundedLogPssKb` | {'int': 7303} |
| `boxNodeOtherPssKb` | {'int': 7303} |
| `cookiePersistPssKb` | {'int': 7303} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7303} |
| `execDaemonWindowProcesses` | {'int': 7303} |
| `execDaemonWindowPssKb` | {'int': 7303} |
| `kind` | {'str': 7303} |
| `playwrightServerPssKb` | {'int': 7303} |
| `playwrightWorkerPssKb` | {'int': 7303} |
| `sandHostPssKb` | {'int': 7303} |
| `sessionSyncPssKb` | {'int': 7303} |
| `supervisorPssKb` | {'int': 7303} |
| `uaGovernorPssKb` | {'int': 7303} |
| `unrecognizedNodeProcesses` | {'int': 7303} |
| `unrecognizedNodePssKb` | {'int': 7303} |
| `webBotAuthPssKb` | {'int': 7303} |
| `windowRouterPssKb` | {'int': 7303} |
| `xfcePanelPssKb` | {'int': 7303} |
| `xvfbPssKb` | {'int': 7303} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1616} |
| `kind` | {'str': 1616} |
| `source` | {'str': 1616} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7303 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
